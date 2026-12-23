# EPC Band Calculator

[Open the calculator](https://w3kay.github.io/epc-band-calculator/)

A free EcoWise EPC tool for checking a domestic energy efficiency score in England and Wales. Enter a whole number of 1 or more, move the slider or use the plus and minus buttons. For example, 64 is band D, five points below C.

The calculator interprets an existing score. It cannot assess a property, predict the effect of improvements or issue a certificate. For an official record, [find an EPC on GOV.UK](https://www.gov.uk/find-energy-certificate).

## Check the bands

| Band | Score |
| --- | --- |
| A | 92 and above |
| B | 81–91 |
| C | 69–80 |
| D | 55–68 |
| E | 39–54 |
| F | 21–38 |
| G | 1–20 |

[Band reference from Herefordshire Council](https://www.herefordshire.gov.uk/community/energy-performance-certificates-map/)

## Run locally

Download **index.html** and open it in a browser. No dependencies, build step, accounts or API keys are required. Scores stay in your browser.

## Test a change

Check the lowest score in each row and one point below it. At 68 the result should show one point to C. Press + to see C and 12 points to B. At 92 the result should show the highest band. Try a blank value, zero and a decimal to check validation.

Issues and pull requests are welcome. For a calculation issue, include the score and expected result. Please leave out addresses and personal details.

[MIT licence](LICENSE)
