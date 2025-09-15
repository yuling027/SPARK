SPARK project - Smart Parkinson's disease Assessment Tool

1. The Goal
This is the final project of our 9 weeks long Data science & AI bootcamp. Our goal is to develop a model to diagnose Parkinson's disease from Apple Watch data (rotation and accelaration) and questionnaire data.
Here are the pitch slides.

2. The Data
The PADS dataset is available on PhysioNet

Here are the instructions to download: Download the ZIP file (735.0 MB) Download the files using your terminal: wget -r -N -c -np https://physionet.org/files/parkinsons-disease-smartwatch/1.0.0/ Download the files using AWS command line tools: aws s3 sync --no-sign-request s3://physionet-open/parkinsons-disease-smartwatch/1.0.0/ DESTINATION

3. The baseline (work already done)
https://imigitlab.uni-muenster.de/published/pads-project

4. How to navigate
The backend and notebooks for running different models are in <spark main> folder
The frontend for the streamlit webapp is in <spark app master> folder
This is the link to the streamlit app: https://spark-app.streamlit.app/
