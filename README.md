# 100-Youtube-Auto-Subscribers-Using-Localhost
100 Youtube Auto Subscribers Using Localhost Using Python

# 🚀 Auto YouTube Channel Subscriber (Localhost)

An automated tool to subscribe to YouTube channels using Python, Selenium, and a local Chrome debugging instance. It automatically cycles through multiple logged-in accounts and brand profiles to perform subscriptions.

> ⚠️ **Disclaimer:** This information and tool are strictly for **educational purposes only**. The author is not responsible for any kind of illegal activity, Terms of Service violations, or misuse done by this tool. Use at your own risk.

## 📺 Video Tutorial
Watch the setup and usage guide here: [YouTube Tutorial](https://www.youtube.com/watch?v=FVumnHy5Tzo&t=1s&ab_channel=HelloWorld)  
*(Note: Watch up to **3:46**, then refer to the remaining code/setup instructions below).*

---

## ⚙️ Step 1: Install Dependencies

This script requires a specific older version of Selenium. The latest versions will **not** work. Open your terminal/command prompt and run:

```bash
# Uninstall any current version of Selenium
pip uninstall selenium

# Install the required version
pip install selenium==4.2.0

# Install additional required libraries
pip install Random 

# Verify the Selenium version
python -c "import selenium; print(selenium.version)"

Step 2: Launch Chrome in Debug Mode
You need to launch Chrome with remote debugging enabled and bypass any location restrictions (using an extension like Touch VPN if necessary).

Open Command Prompt as Administrator.
Navigate to your Chrome installation directory (adjust the path if yours is different):

cd "C:\Program Files (x86)\Google\Chrome\Application"

Launch Chrome with a custom localhost data directory:

chrome.exe --remote-debugging-port=9222 --user-data-dir="C:\Your\Custom\Localhost\Path"

chrome.exe --remote-debugging-port=9222 --user-data-dir="C:\Users\Hp\Desktop\Bots\Chromedriver\Localhost"

🛠️ Step 3: Configure the Script
Before running the automation, you must prepare your accounts and edit the script:
Account Setup: You must be logged into 10+ Google accounts in the localhost Chrome profile you just launched. Note: Each account must have 10+ Brand Accounts attached for the auto-subscribe switching to work properly.
