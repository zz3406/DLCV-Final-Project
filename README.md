# DLCV-Final-Project
Monocular Depth Sensing with a Metasurface

I use a CNN and a fine-tuned Depth Anything V2 encoder to estimate the distance to a point source from a single image of its point spread function (PSF).

The final report describes the metasurface setup, simulations, and results. The notebook contains the training and evaluation code.

train_data contains simulated PSFs for training and validation. test_data contains 70 measured PSFs for testing. test_data_backup holds the 20 cm calibration image.

pretrained_models contains the original Depth Anything V2 model. The .pth files contain the trained weights.

To run the project, open final_project_zz3406.ipynb in Jupyter from this folder using Python with NumPy, Matplotlib, Pillow, PyTorch, torchvision, and Transformers installed. Run all cells in order to train and evaluate both models. This overwrites the saved weights.
