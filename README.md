# AST Flask Login

A Flask-based web application for automated antibiotic susceptibility testing using a YOLOv5-based computer vision pipeline.

## Features

- User registration and login flow
- Flask web interface for image analysis
- Antibiotic susceptibility image processing workflow
- YOLOv5 model integration for detection/segmentation
- Static result display for processed images and video output

## Tech Stack

- Python
- Flask
- SQLite
- YOLOv5
- OpenCV / PyTorch ecosystem
- HTML/CSS templates

## Key Files

```text
app.py                 Flask application entry point
segment/predict.py     Segmentation/inference workflow
templates/             Login and user interface pages
static/                Static assets and output display paths
best.pt                Trained model weights
obj_det.pt             Object detection model weights
```

## Run Locally

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the Flask app:

```bash
python app.py
```

Then open:

```text
http://127.0.0.1:5000
```

## Note

`user_data.db` is intentionally excluded from git because it is generated locally and can contain user data.
