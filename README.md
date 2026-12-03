# Academic Writing Assistant

Academic Writing Assistant is a Microsoft Word add-in that helps you write academic
English. It checks grammar, vocabulary and coherence on your own computer, and finds numbers and field terms that are used inconsistently across the document. It can also
ask an AI provider for a second opinion when you choose to send a paragraph.

This repository hosts the released installers only. The source code is private.

## Requirements

- Windows 10 or Windows 11 (64-bit)
- Microsoft Word 2016 or later, or Microsoft 365 desktop
- About 8 GB of free disk space for a full install (about 2.5 GB without CoEdIT)

You do not need administrator rights, winget, Java or Python. The installer downloads
what it needs into your user profile and checks every program it downloads against a
SHA-256 checksum before using it.

## Install and use

1. Download `awctl.exe` from the latest release:
   https://github.com/wosonday/academic-writing-releases/releases/latest
2. Double-click `awctl.exe` and press Enter (or type `Y`) when it asks to install Academic
   Writing. You can also run `.\awctl.exe install` in PowerShell.

   The installer first prints a plan with the download size of each part and the free
   space on your drive. Then it downloads the app, creates a localhost certificate, trusts
   it for the current user, registers the add-in with Word and installs every component:

   - `autostart`: Word startup template (`AcademicWriting.dotm` in `%APPDATA%\Microsoft\Word\STARTUP`) that starts Academic Writing automatically when Word opens
   - `lt`: LanguageTool local grammar server (Java is downloaded for you, about 300 MB)
   - `mt`: local translation engine for English and Vietnamese (about 1 GB)
   - `quality`: Hy-MT2 quality translation engine with llama.cpp (about 1.2 GB)
   - `coedit`: CoEdIT editing model (Python, PyTorch and the model, about 5 GB)

   Parts that are already installed are skipped, so you can run the installer again
   after a failed or interrupted download. If one part fails, the others still install
   and a summary at the end shows what needs attention.
3. Open Microsoft Word. Academic Writing starts automatically in a minimized window (if it
   is already running, opening Word leaves the existing window untouched).
   Find the **Academic Writing** tab on the Word ribbon and click **Open Assistant**.
   Close the Academic Writing window when you finish to stop the backend and every local
   service (closing Word does not stop Academic Writing automatically).

   If your machine blocks Word macros, open **Academic Writing** from the Start Menu or
   the Desktop before opening Word as before, or install with `--skip autostart`.
4. For custom installs in PowerShell, use `--skip` (comma separated) to leave parts out. For
   example, on a laptop with a small disk or if you do not want Word auto-start:

   ```powershell
   .\awctl.exe install --skip coedit
   .\awctl.exe install --skip autostart
   ```

   To install only some parts, use `--with lt,mt` instead.

The installer also places `aw.exe` in the install folder
(`%LOCALAPPDATA%\academic-writing\app`). The shortcut runs `aw.exe` in its own window, and
closing that window stops all background services.

## Field dictionaries (optional)

**Check terms** and the field terms sent with AI actions use English and Vietnamese field dictionaries in the hmdict format. To try them, download `example-dictionary.zip` from the release and unzip it to a folder such as `C:\Dictionaries`. Then add `dicts_registry = 'C:\Dictionaries\dicts.json'` under `[personal]` in `%LOCALAPPDATA%\academic-writing\app\config.toml` and restart Academic Writing.

To add your own dictionary, put its folder next to `example` and list it in `dicts.json`, for example `{"dictionaries": ["example", "my-field"]}`. Each folder holds `data/glossary.tsv`: a first line `# hmdict-v1 name=my-field cols=en,vi count=<number of terms>`, then one `English<TAB>Vietnamese` pair per line. An optional `data/terms.json` adds abbreviations and synonyms. When present, it replaces the term groups from `glossary.tsv` for **Check terms**, so include every term group in it. Without a dictionary every other feature works as before.

## Check the installation

```powershell
.\awctl.exe doctor
```

`doctor` reports the backend, the certificate, the Word registration, Word auto-start and
each component. The status page is at https://localhost:3100 while the Academic Writing
window is open.

## Update

Download the new `awctl.exe` and run `.\awctl.exe install` again (or double-click `awctl.exe`
on a machine where Academic Writing is not installed yet). Your settings, personal dictionary
and downloaded models are kept.

If your machine already had an earlier version installed, close Word and delete the
contents of `%LOCALAPPDATA%\Microsoft\Office\16.0\Wef` (the Word add-in cache) once so
Word loads the new **Academic Writing** ribbon tab.

## Uninstall

```powershell
.\awctl.exe uninstall --purge
```

This removes the Word registration, the Word auto-start template, the Start Menu and
Desktop shortcuts, the install folder and the localhost certificate for the current user.

## SmartScreen note

The executables are not code signed. Windows SmartScreen may show "Windows protected your
PC" on the first run. Choose "More info" and then "Run anyway". Each release includes
`SHA256SUMS.txt` so you can verify your download.

## Privacy

Everything runs on your computer. Your documents are not uploaded anywhere. Text leaves your machine only when you preview a request, confirm it and have configured an AI provider in the settings. Check consistency sends only the sentences and table cells that contain NSE, R² or PBIAS values, and never to a free or OpenRouter provider. Check terms, local checks, spelling, writing rules and the local translation
engines work offline. The installer contacts only the download sites of the components
(GitHub, Adoptium, python.org, LanguageTool and Hugging Face).
