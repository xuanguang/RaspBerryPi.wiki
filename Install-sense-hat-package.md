First of all, we need to install the package 'sense-hat', or we cannot use the functions in the package to go to the next step.

If we install 'sense-hat' in the real **RespberryPI board**, it is very easy, just follow the official steps, use this [installation guide](https://www.raspberrypi.org/documentation/hardware/sense-hat/README.md) as a reference. As below.
```
sudo apt-get update
sudo apt-get install sense-hat
sudo reboot
```
But if we install 'sense-hat' in another Ubuntu system (such as Desktop, 'Bash on Ubuntu on Windows', etc.), it is much different.
**1. Normal Ubuntu** <br />
We can download 'sense-hat' package first, from this [link](https://pypi.python.org/packages/15/be/b4fb144778db838aaf6bf86d939407627b2e6283503fa91195dbcafeb6c6/sense-hat-2.2.0.tar.gz#md5=69929250cb72349a8a82edf2584b1d83) on this [page](https://pypi.python.org/pypi/sense-hat#downloads).
```
wget https://pypi.python.org/packages/15/be/b4fb144778db838aaf6bf86d939407627b2e6283503fa91195dbcafeb6c6/sense-hat-2.2.0.tar.gz#md5=69929250cb72349a8a82edf2584b1d83
```
Then we get the package file 'sense-hat-2.2.0.tar.gz', install it manually. (Before do this, make sure you are a **'root'** user first, this is very important!)
```
pip install .\sense-hat-2.2.0.tar.gz
```
**2. Bash on Ubuntu on Windows** <br />
This is a subsystem on Windows. For easy code usage by VScode, sometimes we need to configure it.
In fact, it is very easy, we just need to add 'python -m' in front of the command above, like this.
```
_python -m pip install .\sense-hat-2.2.0.tar.gz_
_Processing f:\study\respberrypi\raspberrypi\sensehat\officialdemo\packages\sense-hat-2.2.0.tar.gz_
_Collecting pillow (from sense-hat==2.2.0)_
  _Downloading Pillow-5.0.0-cp27-cp27m-win_amd64.whl (1.5MB)_
    _100% |¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€| 1.5MB 605kB/s_
_Collecting numpy (from sense-hat==2.2.0)_
  _Downloading numpy-1.14.2-cp27-none-win_amd64.whl (13.3MB)_
    _100% |¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€¨€| 13.3MB 56kB/s_
_Installing collected packages: pillow, numpy, sense-hat_
  _Running setup.py install for sense-hat ... done_
_Successfully installed numpy-1.14.2 pillow-5.0.0 sense-hat-2.2.0_
```