# Python Installation Guide for Windows 10/11

Here is the step-by-step guide to install Python on Windows 10/11 and check the version.

---

## 1. Download Python

Go to the official Python download page and download the latest Windows version.

**Official Python Download Link:**
https://www.python.org/downloads/

Use the official Python website only. Do not download Python from third-party websites.

---

## 2. Run the Installer

After downloading Python:

1. Double-click the Python installer file.
2. On the first setup screen, tick this option:

```cmd
Add python.exe to PATH
```

This is very important because it allows you to run Python from Command Prompt or PowerShell.

3. Click:

```cmd
Install Now
```

4. Wait for the installation to complete.
5. Click **Close**.

Python’s official Windows documentation says PATH is optional when using the `py` launcher, but adding Python to PATH is still helpful for beginners.

---

## 3. Check Python Version

Open **Command Prompt**.

Press:

```cmd
Windows + R
```

Type:

```cmd
cmd
```

Press **Enter**.

Now run:

```cmd
python --version
```

You should see something like:

```cmd
Python 3.x.x
```

You can also check using:

```cmd
py --version
```

The `py` command uses the Python launcher on Windows. It is useful for managing Python versions on Windows.

---

## 4. Check pip Version

`pip` is used to install Python packages.

Run:

```cmd
pip --version
```

Or use this recommended command:

```cmd
python -m pip --version
```

---

## 5. Useful pip Commands

See all installed Python packages:

```cmd
python -m pip list
```

Check details of an installed package:

```cmd
python -m pip show package-name
```

Example:

```cmd
python -m pip show pandas
```

---

## 6. Install Python Packages Using pip

Many Python packages do not come with Python by default. You need to install them separately using `pip`.

---

## Example 1: Install NumPy

**NumPy** is used for numbers, arrays, and scientific calculations.

Install command:

```cmd
python -m pip install numpy
```

---

## Example 2: Install Matplotlib

**Matplotlib** is used to create graphs and charts in Python.

Install command:

```cmd
python -m pip install matplotlib
```

---

## Example 3: Install pandas

**pandas** is used for working with data, Excel/CSV files, and tables.

Install command:

```cmd
python -m pip install pandas
```

Check if pandas is installed:

```cmd
python -m pip show pandas
```

---

## 7. Check Installed Packages

To see all installed Python packages, run:

```cmd
python -m pip list
```

---

## Important Commands Summary

```cmd
python --version
py --version
pip --version
python -m pip --version
python -m pip list
python -m pip install numpy
python -m pip install matplotlib
python -m pip install pandas
python -m pip show pandas
```

---

## Conclusion

In this guide, you learned how to:

* Download Python for Windows 10/11
* Install Python correctly
* Add Python to PATH
* Check Python version
* Check pip version
* Install Python packages using pip
* View installed Python packages
