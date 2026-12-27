# SmartBot AI Assistant

A rule-based desktop chatbot in Python. This was Project 1 of my AI internship at DecodeLabs.

![SmartBot answering a question about machine learning](images/smartbot.png)

## Run it

You need Python 3. There is nothing else to install.

```bash
git clone https://github.com/zahidkazim110/DecodeLabs-Internship.git
cd DecodeLabs-Internship
python chatbot.py
```

On Linux, install Tkinter first: `sudo apt install python3-tk`

## Things to type

| Type this | SmartBot answers with |
|---|---|
| `hello` | A greeting |
| `date` or `time` | Today's date or the current time |
| `add 10 20` | 30.0 |
| `subtract 20 10` | 10.0 |
| `multiply 5 6` | 30.0 |
| `divide 20 4` | 5.0 |
| `tell me a joke` | A joke |
| `motivate me` | A short quote |
| `python`, `ai` or `machine learning` | A one-line explanation |

## How it works

`get_response()` in `chatbot.py` checks the message for a command such as `date` or `add`. If there is none, it looks the message up in a dictionary of known replies. Tkinter draws the chat window.
