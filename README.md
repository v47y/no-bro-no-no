# OpenCV Image Studio

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-27338e?style=for-the-badge&logo=opencv&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

## Grade 11 IT — End-of-Semester Project

**School:** NAS  
**Teacher:** Mr. Munir M. Amer  
**Development Environment:** Google Colab  
**Programming Language:** Python  
**Project Status:** In Development

---

## 1. Project Overview

OpenCV Image Studio is a Python-based photo editing application
developed using OpenCV and Google Colab.

Our editor helps school yearbook teams turn ordinary photographs
into professional, consistent and captioned yearbook photographs.

The application allows users to upload photographs, apply different
editing tools, adjust settings, combine multiple edits, preview
results and save finished photographs without modifying the
original image.

## 2. Project Objectives

- Develop four different image editing functions using OpenCV.
- Create a simple and interactive numbered menu.
- Allow users to customize their photographs.
- Combine multiple edits into one automatic preset.
- Preview edited photographs directly in Google Colab.
- Save photographs under new filenames.
- Handle errors without crashing the application.
- Demonstrate teamwork through GitHub contributions.

---

## 3. Team Members and Responsibilities

| Member | Role | Responsibilities |
|---|---|---|
| Editor | Image Editing Developer | Develop framing, colour, annotation and grayscaling functions. |
| Faisal | Software Tester | Test the code, identify errors, implement validation and document results. |
| Issam | File Management Developer | Save edited photographs under new filenames and protect original images. |
| Dawoud | Integration and Demo Developer | Control the results, combine edits, implement the menu and preset, and test the final demonstration. |

All team members must contribute their assigned code using
their own GitHub accounts.

---

## 4. Editing Features

| Feature | Description | OpenCV Function |
|---|---|---|
| Framing | Resize photographs while maintaining their proportions. | `cv2.resize()` |
| Colour | Increase or decrease image brightness. | `cv2.add()` / `cv2.subtract()` |
| Annotation | Add customized text and captions. | `cv2.putText()` |
| Grayscaling | Convert coloured photographs into grayscale. | `cv2.cvtColor()` |
| Preset | Combine three editing functions automatically. | Multiple functions |
| Preview | Display the current edited photograph. | `cv2_imshow()` |
| Save | Save the finished photograph under a new filename. | `cv2.imwrite()` |

---

## 5. Technologies Used

- Python
- OpenCV
- NumPy
- Google Colab
- GitHub

All coding, testing and demonstrations will be completed
using Google Colab.

No local Python installation is required.

Google Colab: https://colab.research.google.com/

---

## 6. Repository Structure

```text
OpenCV-Image-Studio/
│
├── README.md
├── main.py
├── OpenCV_Image_Studio.ipynb
│
├── contributions/
│   ├── editor.ipynb
│   ├── faisal.ipynb
│   ├── issam.ipynb
│   └── dawoud.ipynb
│
├── inputs/
│   ├── portrait.jpg
│   └── landscape.jpg
│
└── outputs/
    ├── portrait_edited.jpg
    └── landscape_edited.jpg
```

The individual notebooks contain each teammate's contributions.

The main notebook contains the complete integrated application.

---

## 7. Getting Started

### Step 1 — Open Google Colab

Visit:

https://colab.research.google.com/

### Step 2 — Open the GitHub Repository

1. Select File.
2. Select Open notebook.
3. Select the GitHub tab.
4. Enter our GitHub repository URL.
5. Open `OpenCV_Image_Studio.ipynb`.

### Step 3 — Import the Required Libraries

Run the following code in the first cell:

```python
import cv2
import numpy as np
import os

from google.colab import files
from google.colab.patches import cv2_imshow

os.makedirs("inputs", exist_ok=True)
os.makedirs("outputs", exist_ok=True)

print("OpenCV Image Studio is ready!")
```

### Step 4 — Upload a Photograph

```python
uploaded = files.upload()
```

Select a portrait or landscape photograph from your device.

### Step 5 — Run the Application

Select:

Runtime > Run all

Follow the instructions displayed by the application.

---

## 8. Individual Coding Responsibilities

### Editor — Image Editing Developer

**Assigned notebook:** `contributions/editor.ipynb`

The editor is responsible for creating four separate
image editing functions.

Required functions:

```python
resize_image(image, width)
adjust_brightness(image, brightness)
add_caption(image, text)
grayscale_image(image)
```

Each function must return the edited image so that another
function can continue editing it.

#### Tasks

- [ ] Create the framing function.
- [ ] Maintain the original image proportions.
- [ ] Create the brightness adjustment function.
- [ ] Create the annotation function.
- [ ] Create the grayscale function.
- [ ] Support annotation on grayscale photographs.
- [ ] Test all four functions individually.
- [ ] Save the notebook to GitHub.

Suggested commit message:

`Add four OpenCV image editing functions`

---

### Faisal — Software Tester

**Assigned notebook:** `contributions/faisal.ipynb`

Faisal is responsible for testing the application and
ensuring that incorrect inputs do not cause it to crash.

#### Tasks

- [ ] Test all four editing functions.
- [ ] Test missing and incorrect image filenames.
- [ ] Check whether images load successfully.
- [ ] Validate menu selections.
- [ ] Validate image width values.
- [ ] Validate brightness values.
- [ ] Identify and correct programming errors.
- [ ] Complete the five required project tests.
- [ ] Record actual test results in README.md.
- [ ] Save the notebook to GitHub.

Example image validation:

```python
if image is None:
    print("Error: Image could not be opened. Try again.")
```

Example menu validation:

```python
if choice not in ["1", "2", "3", "4", "5", "6", "7", "8"]:
    print("Invalid choice. Please try again.")
```

Suggested commit message:

`Add input validation and application tests`

---

### Issam — File Management Developer

**Assigned notebook:** `contributions/issam.ipynb`

Issam is responsible for saving the finished photograph
under a new filename without modifying the original image.

Required function:

```python
save_image(image, filename)
```

#### Tasks

- [ ] Create the outputs folder.
- [ ] Allow users to enter a new filename.
- [ ] Validate the output filename.
- [ ] Prevent original images from being overwritten.
- [ ] Save photographs using OpenCV.
- [ ] Check whether the save operation was successful.
- [ ] Allow users to download edited photographs.
- [ ] Save the notebook to GitHub.

Example saving code:

```python
os.makedirs("outputs", exist_ok=True)

output_path = "outputs/edited_photo.jpg"

if not os.path.exists(output_path):
    success = cv2.imwrite(output_path, image)

    if success:
        print("Image saved successfully!")
        files.download(output_path)
    else:
        print("Error: Image could not be saved.")
else:
    print("Filename already exists. Choose a new filename.")
```

Suggested commit message:

`Implement safe image saving and downloading`

---

### Dawoud — Integration and Demo Developer

**Assigned notebook:** `contributions/dawoud.ipynb`

Dawoud is responsible for combining all team members'
contributions into one complete working application.

#### Tasks

- [ ] Import all required libraries.
- [ ] Create the image upload and loading system.
- [ ] Create the interactive numbered menu.
- [ ] Connect all four editing functions.
- [ ] Implement adjustable user settings.
- [ ] Maintain the current edited image.
- [ ] Combine three edits into one preset.
- [ ] Implement the image preview.
- [ ] Connect Issam's saving function.
- [ ] Integrate Faisal's error handling.
- [ ] Test the complete application.
- [ ] Prepare the two-minute demonstration.
- [ ] Upload the final integrated notebook.
- [ ] Export the final application as main.py.

Example preview code:

```python
cv2_imshow(current_image)
```

Example preset structure:

```python
def yearbook_preset(image, width, caption):
    image = resize_image(image, width)
    image = grayscale_image(image)
    image = add_caption(image, caption)
    return image
```

Suggested commit message:

`Integrate editing functions, menu and yearbook preset`

---

## 9. Application Menu

The application will display the following numbered menu:

```text
=================================
       OPENCV IMAGE STUDIO
=================================

1. Resize Image
2. Adjust Brightness
3. Add Caption
4. Convert to Grayscale
5. Apply Yearbook Preset
6. Preview Current Image
7. Save and Download Image
8. Exit

=================================
Enter your choice:
```

Every new edit will be applied to the current edited image
rather than restarting from the original photograph.

---

## 10. Adjustable Settings

Users can customize their photographs using the following
adjustable settings:

| Setting | Example Value |
|---|---|
| Image width | 800 pixels |
| Brightness | 30 |
| Caption | Grade 11 Yearbook |

Invalid settings will display an error message and allow
the user to try again.

---

## 11. Automatic Yearbook Preset

The Yearbook Preset combines three editing functions
in the following order:

1. Resize the photograph.
2. Convert the photograph into grayscale.
3. Add a customized caption.

Each editing function uses the result of the previous
function.

```mermaid
flowchart TD
    A[Upload Original Image] --> B[Resize Image]
    B --> C[Convert to Grayscale]
    C --> D[Add Custom Caption]
    D --> E[Preview Result]
    E --> F[Save New Image]
```

This preset allows yearbook teams to produce consistent
photographs quickly and efficiently.

---

## 12. Application Workflow

```mermaid
flowchart TD
    A[Start Application] --> B[Upload Image]
    B --> C{Image Valid?}
    C -->|No| B
    C -->|Yes| D[Display Main Menu]
    D --> E[Choose Editing Option]
    E --> F{Valid Choice?}
    F -->|No| D
    F -->|Yes| G[Apply Edit]
    G --> H[Preview Result]
    H --> I{Save Image?}
    I -->|No| D
    I -->|Yes| J[Save Under New Filename]
    J --> K[Download Image]
    K --> L[Exit or Continue Editing]
```

---

## 13. GitHub Collaboration

Each team member must work on their assigned notebook
to avoid overwriting another teammate's work.

### How to Upload Your Google Colab Code to GitHub

1. Open your assigned Google Colab notebook.
2. Make sure you are working with the latest version.
3. Complete your assigned coding tasks.
4. Run and test your code.
5. Select File.
6. Select Save a copy in GitHub.
7. Authorize GitHub access if requested.
8. Select our shared repository.
9. Select the appropriate branch.
10. Enter your assigned notebook's file path.
11. Write a descriptive commit message.
12. Save the notebook.
13. Inform Dawoud that your code is ready for integration.

### Commit Messages

| Member | Commit Message |
|---|---|
| Editor | Add four OpenCV image editing functions |
| Faisal | Add input validation and application tests |
| Issam | Implement safe image saving and downloading |
| Dawoud | Integrate editing functions, menu and preset |

Every teammate must contribute using their own GitHub account.

---

## 14. Testing and Quality Assurance

The following five tests are required by the project.

| ID | Test | Procedure | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| T01 | Portrait Photo | Apply the automatic preset to a portrait. | Resizing, grayscale and caption are visible. | Pending | Not Tested |
| T02 | Landscape Photo | Apply all four edits individually and open saved results. | All four editing functions work correctly. | Pending | Not Tested |
| T03 | Different Settings | Resize the same original image to 400 and 800 pixels. | Two photographs with different widths are produced. | Pending | Not Tested |
| T04 | Missing Image | Enter an incorrect filename. | An error appears and the user can try again. | Pending | Not Tested |
| T05 | Invalid Choice | Enter option 99 followed by option 1. | Invalid input is rejected and the menu continues. | Pending | Not Tested |

Faisal will update the actual results and status after
completing each test.

Failed tests must be corrected and tested again.

### Bug Report

| Bug ID | Description | Solution | Status |
|---|---|---|---|
| B01 | To be recorded | To be recorded | Pending |

---

## 15. Error Handling

The application will handle the following errors:

- Missing image files.
- Incorrect filenames.
- Invalid menu selections.
- Invalid image dimensions.
- Incorrect brightness values.
- Invalid output filenames.
- Attempts to overwrite original photographs.
- Unsuccessful image-saving operations.

The application should display clear error messages
instead of crashing.

---

## 16. Sample Photographs

### Portrait Photograph

**Original:** `inputs/portrait.jpg`

**Edited:** `outputs/portrait_edited.jpg`

### Landscape Photograph

**Original:** `inputs/landscape.jpg`

**Edited:** `outputs/landscape_edited.jpg`

The original and edited photographs will be uploaded
to the GitHub repository after testing.

---

## 17. Development Progress

### Phase 1 — Setup

- [ ] Accept GitHub invitations.
- [ ] Connect Google Colab to GitHub.
- [ ] Create individual notebooks.
- [ ] Upload two sample photographs.
- [ ] Complete the first working edit.
- [ ] Save and inspect the first edited photograph.

### Phase 2 — Development

- [ ] Complete framing.
- [ ] Complete brightness adjustment.
- [ ] Complete annotation.
- [ ] Complete grayscaling.
- [ ] Complete error handling.
- [ ] Complete image saving.

### Phase 3 — Integration

- [ ] Create the interactive menu.
- [ ] Connect all editing functions.
- [ ] Implement adjustable settings.
- [ ] Implement the automatic preset.
- [ ] Implement image preview.
- [ ] Combine all team contributions.

### Phase 4 — Testing

- [ ] Complete portrait photo test.
- [ ] Complete landscape photo test.
- [ ] Complete different settings test.
- [ ] Complete missing image test.
- [ ] Complete invalid menu choice test.
- [ ] Record actual test results.
- [ ] Fix and retest identified errors.

### Phase 5 — Submission

- [ ] Upload the final Google Colab notebook.
- [ ] Export and upload main.py.
- [ ] Upload original sample photographs.
- [ ] Upload edited photographs.
- [ ] Complete README documentation.
- [ ] Verify all team contributions.
- [ ] Verify teacher access.
- [ ] Prepare the final demonstration.
- [ ] Submit the GitHub repository link.

---

## 18. Final Demonstration

The team will deliver a two-minute demonstration
using Google Colab.

| Time | Member | Responsibility |
|---|---|---|
| 0:00–0:30 | Editor | Explain the four editing functions. |
| 0:30–1:00 | Dawoud | Run the preset and change an adjustable setting. |
| 1:00–1:30 | Faisal | Demonstrate testing and error handling. |
| 1:30–2:00 | Issam | Save, download and display the finished photograph. |

Each teammate will explain a piece of code that
they personally contributed.

---

## 19. Assessment Criteria

| Category | Marks |
|---|---:|
| Four working edits | 20 |
| Preset and adjustable setting | 20 |
| Load, preview, save and error handling | 20 |
| Five tests and sample results | 15 |
| GitHub contributions and README | 15 |
| Demo and suitability for the user | 10 |
| **Total** | **100** |

---

## 20. Final Submission Requirements

The final GitHub repository must include:

- Complete Google Colab notebook.
- Final main.py file.
- Individual team contributions.
- Two original sample photographs.
- Edited output photographs.
- Five documented test results.
- Complete README documentation.

To export main.py from Google Colab:

1. Open the completed notebook.
2. Select File.
3. Select Download.
4. Select Download .py.
5. Rename the downloaded file to main.py.
6. Upload it to the GitHub repository.

The teacher must have access to the repository
before the final submission.

---

## Credits

Developed by the Grade 11 IT OpenCV Image Studio Team.

- Editor — Image Editing Developer
- Faisal — Software Tester
- Issam — File Management Developer
- Dawoud — Integration and Demo Developer

**NAS | Grade 11 Information Technology | 2026–2027**
