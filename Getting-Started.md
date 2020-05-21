## Introduction  
This page shows you how to setup `penta` on your system.  
 you can either [use the available Dockerfile to create an penta image](#Docker), [use Python Package Index(pip)](#Automated-Installation) or [install penta manually(pipenv)](#Manual-Installation). For more information about calling and using `penta`, see the [Usage](Usage) wiki page.  

**Note:** `penta` was made to work on **Unix-based systems**, in particular macOS and Linux. `penta` was tested to work as intended on macOS Mojave, Arch Linux and Ubuntu. This package may not work properly on other, untested OS. In this case, feel free to open an [issue](https://github.com/takuzoo3868/penta/issues).

## Automated Installation  
TBA

## Docker  
TBA

## Manual Installation  
`penta` requires the following packages.

- Python3.7+ (pyenv)
- pipenv

Resolve python package dependency.
```
$ git clone https://github.com/takuzoo3868/penta.git && cd penta
$ pipenv install --python 3.7
```

If you are willing to contribute as a developer, please also install a developer package using `pipenv install --dev`.
