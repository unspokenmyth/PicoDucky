<h1 align="center">pico-ducky</h1>

<div align="center">
  <strong>Make a cheap but powerful USB Rubber Ducky with a Raspberry Pi Pico 2W</strong>
</div>

<br />

<div align="center">
  <img alt="GitHub code size in bytes" src="https://img.shields.io/github/languages/code-size/dbisu/pico-ducky">
  <img alt="GitHub license" src="https://img.shields.io/github/license/dbisu/pico-ducky">
  <a href="https://github.com/dbisu/pico-ducky/graphs/contributors"><img alt="GitHub contributors" src="https://img.shields.io/github/contributors/dbisu/pico-ducky"></a>
  <img alt="GitHub commit activity" src="https://img.shields.io/github/commit-activity/m/dbisu/pico-ducky">
  <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/dbisu/pico-ducky">
</div>

<br />

---

## My Pico 2W Rubber Ducky 🦆

Welcome to my personal build of the Pico-Ducky! I used a Raspberry Pi Pico 2W to create this project. Below you'll find a simple guide to get started, along with some of my own setup photos and sample payloads.

<br />

<p align="center">
    
</p>

---

## 🚀 Quick Start Guide

Get your USB Rubber Ducky working in just a few minutes! This guide is specifically for the **Raspberry Pi Pico 2W**.

1.  **Download the latest files**: Get the latest release from this repository.
2.  **Enter boot mode**: Hold the `BOOTSEL` button on your Pico 2W while plugging it into a USB port on your computer. It will show up as a removable media device named `RPI-RP2`.
3.  **Install CircuitPython**: Copy the `adafruit-circuitpython-raspberry_pi_pico2_w-en_US-9.2.1.uf2` file to the root of the `RPI-RP2` drive. Your device will reboot and reconnect as a `CIRCUITPY` drive.
4.  **Copy the necessary files**:
    * Copy the `lib` folder to the root of the `CIRCUITPY` drive.
    * Copy all the `.py` files (`boot.py`, `duckyinpython.py`, `code.py`, `webapp.py`, `wsgiserver.py`) to the root of the `CIRCUITPY` drive.
5.  **Add your payload**: Find a payload script and save it as `payload.dd` to the root of the `CIRCUITPY` drive.
6.  **Ready to go!**: Unplug the device from your computer. The next time you plug it in, your payload will automatically run! 🎉

---

## 🔒 Setup and USB Modes

These are crucial for managing your Pico-Ducky and its payloads safely. You'll use a jumper wire to connect specific pins to activate these modes.

### Setup Mode (Stop the Payload)

To prevent the payload from executing when you plug in the Pico, you need to enter "setup mode." This allows you to safely edit files and change payloads on the device without affecting your own computer.

**How to enter setup mode:**
* **Step 1:** Grab a jumper wire.
* **Step 2:** Connect pin 1 (`GP0`) to pin 3 (`GND`) with the jumper wire.
* **Step 3:** Now, plug the device into your computer's USB port. It will show up as a `CIRCUITPY` drive, and the payload will **not** run.

The image below shows the pinout and the correct connection:

![Diagram showing how to connect a jumper wire for setup mode](images/setup-mode.png)

### USB Enable/Disable Mode (Stealth)

By default, the Pico 2W is configured to not appear as a USB drive for stealth purposes. However, if you need to access it, you can use this mode.

**How to enable USB drive mode:**
* **Step 1:** While in setup mode (with the `GP0` to `GND` jumper connected), connect another jumper wire between pin 18 (`GND`) and pin 20 (`GPIO15`).
* **Step 2:** With both jumpers connected, plug the device into your computer. It will now show up as a USB drive.

**How to disable USB drive mode:**
* Simply remove the jumper wire from pin 18 and pin 20. The Pico 2W will default back to its stealth mode.

The image below shows the location of the pins you need to connect:

![Diagram showing how to connect a jumper wire to enable/disable USB boot mode](images/usb-boot-mode.png)

---

## 📝 Example Payloads

Here are a couple of simple Ducky Script payloads to get you started. Save your chosen script as `payload.dd`.

### 1. Hello World!

This payload opens Notepad and types "Hello, World!".

```ducky
DELAY 1000
GUI r
DELAY 500
STRING notepad
ENTER
DELAY 1000
STRING Hello, World!
ENTER
```

### 2. Fun with the Command Prompt

This payload opens the command prompt and uses it to open a website.

```ducky
DELAY 1000
GUI r
DELAY 500
STRING cmd
ENTER
DELAY 1000
STRING start https://google.com
ENTER
```

---

## 💖 Credit

This project is a personal implementation of the fantastic [pico-ducky](https://github.com/dbisu/pico-ducky) repository by dbisu. All core code and original guides were created by them. For more on Ducky Script syntax and examples, see [DuckyScript Info](https://dekunukem.github.io/duckyPad-Pro/doc/duckyscript_info.html).

