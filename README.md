# GPA Calculator

A small Python program that calculates your GPA from the grade points and credits of each subject.

## Requirements

- Python 3.6 or newer
- No extra libraries

## How to run

Save the code as `gpa.py`, then run:

```bash
python gpa.py
```

## Inputs

| Input | Allowed range |
|---|---|
| Number of subjects | 1 to 15 |
| Grade points per subject | 0 to 4 |
| Credits per subject | 1 to 5 |

Text or out-of-range numbers are rejected, and the program asks again.

## Example

```
How many subjects? 2

Subject 1
Enter your points (0-4): 4
Enter your credits (1-5): 3

Subject 2
Enter your points (0-4): 3
Enter your credits (1-5): 2
Your GPA is: 3.60
```

## Formula

GPA = sum of (points × credits) ÷ sum of credits

For the example: (4 × 3 + 3 × 2) ÷ (3 + 2) = 18 ÷ 5 = 3.60

## Limitation

Decimals are accepted for the number of subjects and are cut down to a whole number (for example, 2.5 becomes 2).
