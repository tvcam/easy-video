# YouTube Shorts Automation Pipeline

Automated system to generate, review, and publish cartoon-style YouTube Shorts with ~90% automation.

**Stack:** Rails (web/API/dashboard) + Python (video processing)

## Quick Start

### Prerequisites

- Docker & Docker Compose
- OR locally: Ruby 3.2+, Python 3.11+, PostgreSQL 15+, Redis, FFmpeg

### Setup with Docker

```bash
# Clone and enter directory
cd youtube-automation

# Copy environment file and configure
cp .env.example .env
# Edit .env with your values

# Start all services
docker-compose up -d

# Run database migrations
docker-compose exec rails bundle exec rails db:create db:migrate db:seed

# Access the dashboard
open http://localhost:3000
```

### Local Development Setup

```bash
# Rails setup
cd rails-app
bundle install
rails db:create db:migrate db:seed

# Python workers setup
cd ../python-workers
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Start services
# Terminal 1: Rails server
cd rails-app && rails s

# Terminal 2: Sidekiq
cd rails-app && bundle exec sidekiq

# Terminal 3: Redis (if not running)
redis-server
```

## Configuration

### 1. API Keys (via Dashboard Settings)

Navigate to `http://localhost:3000/dashboard/settings` and add:

- **Claude API Key**: From [Anthropic Console](https://console.anthropic.com/)
- **Leonardo.ai API Key**: From [Leonardo.ai](https://leonardo.ai/)
- **ElevenLabs API Key**: From [ElevenLabs](https://elevenlabs.io/)
- **OpenAI API Key** (optional): For cloud Whisper transcription

### 2. YouTube OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project
3. Enable YouTube Data API v3
4. Create OAuth 2.0 credentials
5. Add redirect URI: `http://your-domain/auth/youtube/callback`
6. Add client ID and secret to `.env`
7. Click "Connect YouTube Channel" in Dashboard Settings

### 3. Content Templates

Customize in Dashboard Settings:

- **Script Prompt**: How Claude generates scripts
- **Image Style**: Style applied to all generated images
- **Default Tags**: Tags added to all YouTube uploads
- **Description Template**: Default video description

## Usage

### Daily Workflow

1. **Add Story Ideas**: Manually or generate with AI
2. **Generate Videos**: Click "Generate" on ideas
3. **Review**: Watch previews, edit titles/descriptions
4. **Approve**: Move to scheduled queue
5. **Publish**: Click publish to upload to YouTube

### Dashboard Pages

- **Dashboard** (`/`): Overview and stats
- **Queue** (`/dashboard/queue`): Story ideas waiting
- **Processing** (`/dashboard/processing`): Videos being generated
- **Review** (`/dashboard/review`): Videos ready for approval
- **Scheduled** (`/dashboard/scheduled`): Approved videos
- **Published** (`/dashboard/published`): Live on YouTube
- **Settings** (`/dashboard/settings`): API keys and templates

## API Endpoints

```
GET    /api/v1/videos           # List videos
POST   /api/v1/videos           # Create video
GET    /api/v1/videos/:id       # Get video details
POST   /api/v1/videos/:id/trigger_generation
GET    /api/v1/videos/:id/status

GET    /api/v1/story_ideas      # List ideas
POST   /api/v1/story_ideas      # Create idea
DELETE /api/v1/story_ideas/:id  # Delete idea
```

## Pipeline Callbacks (Python → Rails)

```
POST /api/v1/pipeline/script_complete
POST /api/v1/pipeline/images_complete
POST /api/v1/pipeline/voice_complete
POST /api/v1/pipeline/captions_complete
POST /api/v1/pipeline/video_complete
POST /api/v1/pipeline/error
```

## Cost Estimates

| Service | Cost per Video | Monthly (100 videos) |
|---------|---------------|---------------------|
| Claude API | ~$0.02 | $2 |
| Leonardo.ai | ~$0.10 | $10 |
| ElevenLabs | ~$0.05 | $5 |
| Whisper | Free (local) | $0 |
| **Total** | ~$0.17 | **~$17** |

## Deployment (Hetzner)

```bash
# On your VPS
git clone <repo> youtube-automation
cd youtube-automation

# Configure environment
cp .env.example .env
nano .env

# Generate secret key
echo "SECRET_KEY_BASE=$(openssl rand -hex 64)" >> .env

# Start with Docker
docker-compose up -d

# Setup Nginx (example config)
sudo apt install nginx certbot python3-certbot-nginx
# Configure nginx to proxy to localhost:3000
```

## Directory Structure

```
youtube-automation/
├── rails-app/          # Rails application
│   ├── app/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── views/
│   │   └── jobs/
│   ├── config/
│   └── db/
├── python-workers/     # Python video processing
│   ├── workers/
│   └── utils/
├── storage/            # Generated media files
│   └── videos/
│       └── {id}/
│           ├── images/
│           ├── voice.mp3
│           ├── captions.srt
│           └── final.mp4
├── docker-compose.yml
└── README.md
```

## Troubleshooting

### Video generation fails
- Check API keys in Settings
- Check Sidekiq logs: `docker-compose logs sidekiq`
- Check Python worker logs

### YouTube upload fails
- Reconnect YouTube in Settings
- Check quota at Google Cloud Console
- Ensure video is under 60 seconds

### Images not generating
- Verify Leonardo API key
- Check rate limits
- Review error messages in Processing tab

## License

MIT
