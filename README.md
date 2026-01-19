# UCF-Crime Feature Extraction (I3D + RAFT)

This repository contains the aligned implementation for extracting I3D and RAFT features from the UCF-Crime dataset. 

## Configuration
- Visual Encoder: I3D (Pre-trained on Kinetics-400)
- Optical Flow: RAFT
- Temporal Resolution: Step 16 / Stack 16
- Target FPS: 24

## Installation
Ensure you have the environment set up using the provided `conda_env.yml`:
```bash
conda env create -f conda_env.yml
conda activate extraction
```
Usage
To run the extraction in the background (using nohup), use the following command structure. Replace the placeholders with your local paths:

```Bash
nohup python main.py \
    feature_type=i3d \
    device=cuda:0 \
    on_extraction=save_numpy \
    extraction_fps=24 \
    step_size=16 \
    stack_size=16 \
    file_with_video_paths=/path/to/your/video_list.txt \
    output_path=/path/to/output/features \
    tmp_path=/path/to/temp_folder_gpu0 \
    > extraction_gpu0.log 2>&1 &
```
The I3D checkpoints (i3d_rgb.pt and i3d_flow.pt) are included in models/i3d/checkpoints/. 
Ensure RAFT checkpoints are placed in models/raft/checkpoints/.
