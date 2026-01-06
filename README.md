Deepfake Detection System
Introduction
Deepfakes, or AI-generated synthetic media, pose significant threats to the authenticity of audio and visual content shared across digital platforms. As these technologies become more accessible and convincing, it becomes crucial to develop tools that can detect manipulated media. This project presents a practical, modular deepfake detection system capable of analyzing images, audio, and videos (with or without audio) for signs of manipulation.

What We Built
This system is a multi-modal deepfake detector that accepts various media types and provides predictions with confidence scores through a user-friendly web interface. It uses:

CNN-based models for detecting tampered images
Wav2Vec 2.0 model for detecting spoofed audio
Custom frame-based video analysis using the same image model over extracted frames
The services are containerized using Docker and communicate through a FastAPI-based gateway.

Models Used
Image/Video Deepfake Detection Model: prithivMLmods/Deep-Fake-Detector-Model
Audio Anti-Spoofing Model: Wav2Vec 2.0 (Facebook AI)
Face Detection Model: WIDERFace_DSFD_RES152.pth (used in face_detection_service)
Architecture Overview
frontend/: Simple HTML/CSS/JS interface to upload files and view results
image_service/: Detects tampered images using a CNN
audio_service/: Detects spoofed audio using Wav2Vec 2.0-based model
video_service/: Extracts frames from video and analyzes using image model
face_detection_service/: Optional component for preprocessing frames or localizing faces
api_gateway/: Routes file uploads to the appropriate backend service
shared/: Shared utility functions
docker-compose.yml: Manages the multi-container setup
Process Workflow
User uploads a media file via the web interface

The file is sent to the API Gateway

Gateway detects media type and forwards to respective service:

Image: Sent to image_service
Audio: Sent to audio_service
Video: Sent to video_service
Predictions are processed:

Image: CNN model classifies as Real or Fake
Audio: Wav2Vec 2.0 model analyzes waveform for spoofing
Video: Frames extracted, each analyzed using CNN, then aggregated
Results are sent back to frontend for display

Setup Instructions
Prerequisites
Docker & Docker Compose
(Optional) Python 3.10+ if running without Docker
Clone the Repository
git clone https://github.com/vanajasathish9032/Deeppfake-detection-system-using-docker.git
cd deepfake-detection-system
Build and Run Containers
docker-compose up --build
This command will build and start all the services defined in the docker-compose.yml file.

Access the Web Interface
Once all services are running, navigate to:

http://localhost:8000
Usage
Upload an image, audio file, or video using the web interface.
The system automatically sends the media to the appropriate service.
The prediction (Real or Fake) is displayed along with a confidence score.
Example Output Screenshots
Image Upload: Image Upload

Audio Upload: Audio Upload

Video Upload: Video Upload

Project Structure
deepfake-detection-system/
├── audio_service/
│   ├── app/
│   │   ├── main.py
│   │   └── model.py
│   ├── uploads/
│   ├── Dockerfile
│   └── requirements.txt
├── face_detection_service/
│   ├── app/
│   │   ├── main.py
│   │   └── model.py
│   ├── uploads/
│   ├── Dockerfile
│   └── requirements.txt
├── image_service/
│   ├── app/
│   │   ├── main.py
│   │   └── model.py
│   ├── uploads/
│   ├── Dockerfile
│   └── requirements.txt
├── video_service/
│   ├── app/
│   │   ├── main.py
│   │   └── model.py
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── script.js
├── shared/
├── docker-compose.yml
└── README.md
Contributing
Contributions are welcome! Please fork the repository and submit a pull request for any enhancements or bug fixes.

License
This project is licensed under the MIT License. See the LICENSE file for details.

Acknowledgments
prithivMLmods/Deep-Fake-Detector-Model
Wav2Vec 2.0
FastAPI — Web framework
Docker — Containerization
📬 Contact
If you have any queries, suggestions, or need help regarding this project, feel free to reach out.
📧 Mail me — I’ll be happy to help!
📮 Email: sathish903250@gmail.com
