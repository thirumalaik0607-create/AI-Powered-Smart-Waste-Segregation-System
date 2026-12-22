# AI-Powered-Smart-Waste-Segregation-System
Develop a smart dustbin that uses AI to identify waste and automatically separates it into three categories 
AI-Powered Smart Waste Segregation System Page 1
AI-POWERED SMART
WASTE SEGREGATION SYSTEM
GitHub Repository README
Project Description
The AI-Powered Smart Waste Segregation System is a student innovation prototype that combines camera-based
image capture, AI image classification, Wi-Fi communication, and servo motor control. An ESP32-CAM captures
an image of a sample waste item. A Python application running on a laptop uses a trained TensorFlow/Keras
model to classify the item and sends the selected category back to the ESP32-CAM. The ESP32-CAM then moves
a servo-operated gate to direct the item toward the corresponding collection bin.
Project Objectives
• Capture waste images using an ESP32-CAM.
• Classify sample items into biodegradable, recyclable, and non-recyclable categories.
• Send AI predictions from a laptop to the ESP32-CAM over Wi-Fi.
• Control a servo-operated gate to demonstrate automatic sorting.
• Build a foundation for a low-cost smart waste-management prototype.
System Workflow
Waste sample → ESP32-CAM image capture → Python application receives image → AI model predicts category
→ Python sends category to ESP32-CAM → Servo moves sorting gate → Sample is directed toward the selected
bin.
Team Module Allocation
Team Member Module Responsibility
THARANI E 01 - ESP32 Firmware Camera configuration, Wi-Fi server and
servo control
VARSHA S K 02 - AI Classification Dataset preparation, model training and
Python prediction
THIRUMALAI K 03 - Integration & Testing Connect AI output to ESP32 and test
classification and sorting
VINEESH D 04 - Documentation Project report, wiring notes, test records
and repository updates
Repository Structure
AI_Smart_Waste_Segregation/
■■■ README.md
■■■ 01_ESP32_Firmware/
■ ■■■ esp32_cam_sorter.ino
■■■ 02_AI_Classification/
■ ■■■ waste_classifier.py
■ ■■■ requirements.txt
■ ■■■ model/
■ ■■■ README.md
■■■ 03_Integration_Testing/
AI-Powered Smart Waste Segregation System Page 2
■ ■■■ INTEGRATION_CHECKLIST.md
■■■ 04_Documentation/
■ ■■■ PROJECT_SUMMARY.md
■■■ .gitignore
Hardware Requirements
• ESP32-CAM AI Thinker board
• FTDI USB-to-TTL programmer
• SG90 servo motor or compatible servo
• Regulated external 5V supply suitable for the servo
• Jumper wires
• Three collection bins and a guarded sorting chute
• Laptop or computer
Software Requirements
• Arduino IDE with ESP32 board support
• ESP32Servo Arduino library
• Python 3.10 or 3.11
• TensorFlow 2.15.1, NumPy, Pillow and Requests
• Google Teachable Machine or another compatible image-classification training tool
Getting Started
1. Upload ESP32-CAM firmware
Open 01_ESP32_Firmware/esp32_cam_sorter.ino in Arduino IDE. Enter your Wi-Fi credentials, select the AI
Thinker ESP32-CAM board, and upload the sketch. GPIO0 must be connected to GND during upload mode.
Disconnect GPIO0 from GND and reset the board after uploading. Open Serial Monitor at 115200 baud and note
the IP address printed by the board.
2. Train the AI model
Use Google Teachable Machine to create an image project with three classes: Biodegradable, Recyclable, and
Non-Recyclable. Train and test the model using varied images. Export the model in Keras format and place
keras_model.h5 and labels.txt inside 02_AI_Classification/model/. These trained files are not included in this
starter repository.
3. Install Python dependencies
cd 02_AI_Classification
python -m pip install -r requirements.txt
4. Run the classifier
Edit ESP32_IP in waste_classifier.py to match the IP address printed in Serial Monitor. Run the application from
the 02_AI_Classification folder:
python waste_classifier.py
Press Enter to scan a sample item. Type q to quit.
AI-Powered Smart Waste Segregation System Page 3
Waste Categories
Category Example test samples
Biodegradable Vegetable peels and leaves
Recyclable Clean paper and clean plastic bottles
Non-recyclable Selected mixed-material wrappers, according to local rules
Wiring and Safety Notes
For the starter setup, GPIO 13 connects to the servo signal wire. The servo VCC connects to an appropriate
regulated external 5V supply, and servo ground connects to the supply ground. Connect the external supply
ground to ESP32-CAM GND. Do not power the servo from the ESP32-CAM 3.3V pin. GPIO 13 is shared with the
microSD interface on common ESP32-CAM boards; do not use the microSD slot in this configuration. Test servo
movement without waste first and guard all moving parts.
Current Scope and Limitations
• The first version uses manual scan triggering from the Python terminal.
• AI inference runs on the laptop, not directly on the ESP32-CAM.
• One servo-operated gate is used in the starter prototype.
• Automatic conveyor feeding and bin-full sensing are not included.
• Predictions depend on the training dataset, lighting, camera angle and item appearance.
• The model may be uncertain or wrong; low-confidence predictions should not trigger sorting.
Future Enhancements
• Add a proximity sensor for automatic image capture.
• Add bin-level sensors and a full-bin alert.
• Improve the mechanical sorting gate and add a guarded conveyor.
• Expand the training dataset and evaluate model accuracy with unseen samples.
• Explore edge inference on a suitable ESP32-S3 or dedicated edge-AI board.
Contributing
Each team member should work in the assigned module folder. Create a separate Git branch, test changes, and
open a pull request for review before merging into the main branch. Do not commit Wi-Fi passwords, API keys,
private credentials, or personal data.
License
Add a license file to this repository if the team intends to make the source code reusable by others. Confirm that all
datasets, images, libraries and model assets may be shared before publishing them.
Conclusion
This prototype demonstrates how AI-based image classification and ESP32-controlled automation can be
combined to explore smarter waste segregation. It provides a modular starting point for team development and
future improvements.
