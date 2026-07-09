# Dataset Generator

**A flexible, rectangular dataset generator** for training neural networks on anything — from letters to mushrooms.  
All configuration is handled through a single JSON file.  
No TensorFlow, no internet required (apocalypse-ready).

---

## Repository Structure
kerasAIne/
├── generate.py # Dataset generator script
├── dataset.json # Settings, letters, image paths

---

## Quick Start

### 1. Prepare `dataset.json`
Change settings of `dataset.json` file in the same folder as `generate.py`:

{
  "settings": {
    "output_dir": "dataset",
    "images_per_class": 7500,
    "image_width": 28,
    "image_height": 28,
    "rgb": false
  },
  "letters": "0123456789АБВГДЕЁЖЗИЙКЛМНОПРСТУФХЦЧШЩЪЫЬЭЮЯ",
  "images": {
    "mushroom": ["dangerous.png", "dangerous_mushroom.png"],
    "kitten": ["cat.png", "sleepy_cat.png"]
  }
}

### 2. Run the generator
python generate.py

(For color icons: python generate.py --rgb)

**The generator** will create a dataset/ folder with images of the specified size.

## letters
A string of characters. Each character becomes a separate class.

## images
A dictionary where the key is the class name and the value is a list of source image paths.

"images": {
  "mushroom": ["mushroom1.png", "mushroom2.png"],
  "sun": ["sun.png", "sun_clouds.png"]
}

##### GL :> #####
