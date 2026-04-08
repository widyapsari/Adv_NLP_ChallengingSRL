# Advanced NLP, P4, 2023
Master of Text Mining, VU University

### Author:
Widya Puspitasari

### Files, input requirements, parameters, output:
Zip file holds following files:

Jupyter notebook files (.ipynb) corresponding to each of the challenge tests:

- These files contain input data (sentences, verb frame and gold labels) to test the corresponding capabilities and the instructions to calculate their failure rate.
    1. Load two pretrained models (Bert and BiLSTM) for SRL.
    2. Obtain predictions using Bert and BiLSTM models.
    3. Generate a one hot-encoding vector that indicates the positions of incorrectly predicted labels.
    4. Calculate the number of mistakes per sentences and the total number of tokens.
    5. Outputs a CSV file with the sentences, gold labels, predicted labels and the parameters calculated. These files are stored in ./output/
    6. Calculate the failure rate for each model.
 