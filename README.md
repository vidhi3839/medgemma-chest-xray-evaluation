# MedGemma-4B Zero-Shot Chest X-Ray Classification

## Overview
This project evaluates Google's MedGemma-4B multimodal medical AI model on a 
zero-shot chest X-ray classification task, distinguishing between Normal and 
Pneumonia cases without any task-specific fine-tuning.

## Model
- **Model:** [google/medgemma-4b-it](https://huggingface.co/google/medgemma-4b-it)
- **Architecture:** Gemma 3 + MedSigLIP vision encoder
- **Released by:** Google Research, 2025

## Dataset
- **Dataset:** Chest X-Ray Pneumonia (Kaggle)
- **Sample size:** 500 images (250 Normal, 250 Pneumonia)

## Results

| Metric | Value |
|--------|-------|
| Overall Accuracy | 56.2% |
| Specificity (Normal detection) | 100.0% |
| Sensitivity (Pneumonia detection) | 12.4% |

![Results](medgemma_results.png)

## Key Finding
MedGemma-4B showed a strong asymmetry in zero-shot classification — perfect 
specificity for normal X-rays but very low sensitivity for pneumonia detection. 
This reveals a systematic bias toward predicting normal findings without 
fine-tuning, consistent with limitations identified in the Med-Gemini paper 
(Saab et al., 2024).

## Connection to Prior Work
This finding directly supports the concern raised in the Med-Gemini paper:
*"further rigorous evaluation will be crucial before real-world deployment 
in this safety-critical domain."*

## Future Directions
- Evaluate with few-shot prompting
- Fine-tune MedGemma on a subset and compare performance
- Test sensitivity to different prompt formulations

## Environment
- Python 3.12
- HuggingFace Transformers
- Google Colab T4 GPU

## References
- Saab et al. (2024). Capabilities of Gemini Models in Medicine. arXiv:2404.18416
- Golden & Pilgrim (2025). MedGemma: Our most capable open models for health AI.
