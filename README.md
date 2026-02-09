```md
# Face Recognition Attendance System (Flask + OpenCV + MediaPipe)

A simple face-recognition attendance system built with Flask, OpenCV, MediaPipe face detection, and SQLite.
You can:
- Add students
- Capture/upload face images per student
- Train a simple classifier (RandomForest)
- Mark attendance by recognizing a face
- View records and export CSV

## Features
- Student registration (SQLite)
- Dataset storage by student ID (`dataset/<id>/`)
- Background model training with progress endpoint
- Attendance marking via image upload
- Attendance history + filters + CSV export
- Basic dashboard stats (last 30 days)

## Project Structure
```

app.py
model.py
requirements.txt
templates/
static/
dataset/          (auto-created)
attendance.db     (auto-created)
model.pkl         (created after training)

````

## Setup
### 1) Create venv
```bash
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
````

### 2) Install dependencies

```bash
pip install -r requirements.txt
```

> If you're running on a server (no GUI), replace `opencv-python` with `opencv-python-headless`.

## Run

```bash
python app.py
```

Open:

* [http://127.0.0.1:5000](http://127.0.0.1:5000)

## How it works (Flow)

1. Add student → creates `dataset/<student_id>/`
2. Upload/capture face images → stored in dataset folder
3. Train model → saves `model.pkl`
4. Recognize face → inserts attendance row into `attendance` table

## API Routes (Quick)

* `/add_student` (GET/POST)
* `/upload_face` (POST)
* `/train_model` (GET)
* `/train_status` (GET)
* `/mark_attendance` (GET)
* `/recognize_face` (POST)
* `/attendance_record` (GET)
* `/download_csv` (GET)
* `/attendance_stats` (GET)

## Notes / Limitations

* This is a simple baseline approach (32x32 grayscale embedding + RandomForest).
* Works best with consistent lighting, frontal faces, and multiple samples per student.
* For stronger accuracy, upgrade to FaceNet/InsightFace embeddings + cosine similarity.

## License

MIT

```
