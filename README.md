# VXY LAB

VXY LAB is VEXYOR's strategy search that runs on your own computer. It builds and tests strategies on market history, using your own blocks, your own strategies and the VEXYOR Community library, and exports the strategies you choose so you can import them into VEXYOR. It is part of every paid plan on [www.vexyor.com](https://www.vexyor.com).

## Download

Take the installer from the [latest release](https://github.com/vexyor/vexyor-lab-releases/releases/latest), or from **Account › Integrations › VXY LAB APP › Downloads** on www.vexyor.com.

| System | File |
|---|---|
| Windows 10 / 11, 64-bit | `VXY-LAB-<version>-Setup-win-x64.exe` |
| Mac, Linux | coming later |

## Check the file before you run it

Each release lists the installer's SHA-256 checksum, and so does the Downloads tab on www.vexyor.com. In PowerShell:

```
Get-FileHash "$env:USERPROFILE\Downloads\VXY-LAB-<version>-Setup-win-x64.exe" -Algorithm SHA256
```

The result must be exactly that checksum. If it differs, delete the file and do not run it.

The installer installs for your Windows user only and needs no administrator rights. It does not carry a publisher certificate yet, so Windows may show "Windows protected your PC": once the checksum matches, choose More info, then Run anyway.

## What is in this repository

Only this page and the releases. VXY LAB is distributed as the installer attached to each release. The "Source code" archives GitHub adds to every release contain this page only, not the program.

Each release also carries `latest.json`, a small file signed by VEXYOR. VXY LAB reads it to tell you when a newer version is out; it never installs anything by itself.

## Help

In VEXYOR, **Account › Integrations › VXY LAB APP** explains what the app does, how its sign-in works and which computer is signed in, and lists the current downloads.
