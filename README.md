# DAMBE_7.5
Data analysis in molecular biology and evolution. Widely used package in research and teaching in molecular biology and evolution. RNA secondary structure modeling and structure-based alignment; functional and comparative genomics; molecular phylogenetics, etc.

The new functions in this version are described in a new MBE paper:
Xia, X. 2026. DAMBE 7.5: new functions for new analyses in molecular biology and evolution. Molecular Biology and Evolution 43(12):msag321
https://doi.org/10.1093/molbev/msag321

Please cite it when you use it. Thank you.

DAMBE is a Windows program but with modifications so that it can be run on Mac and Linux computers through WINE.

**Installation on Windows:**

On the right side of this web page, you see DAMBE_7.5 under "Releases". Clicking it will show DAMBE.msi. Right-click it and choose "Save link as" to save it to your hard drive. Windows may ask you if you really want to save it and may suggest deleting it. Choose "Keep it" to save. Double-click the file to start the installation process. Windows will again take some time to scan the file quietly for viruses. Wait for the scan to finish, and the installation process will start.

If you have installed a previous version of DAMBE, please uninstall it before installing the new version by clicking

Start|Settings|Control Panel|Add/Remove Programs

and proceed to remove DAMBE completely. Check C:\Windows\System32 to make sure that DllWithDialog.DLL is deleted (and manually delete it if it is not) before installing a new version of DAMBE.

**Installation on Linux:**

DAMBE needs Wine to run on Linux. It takes 10-20 minutes to get DAMBE running on a Linux machine.
1. Click the App Store or Package Manager, and choose wine to install. After installation, you may need to run 'winecfg' in a terminal window.
2. Click 'DAMBE_7.5' on the right and download DAMBEX.msi to a directory. Double-click it to start the installation process.
3. Once the installation is completed, you should have a DAMBE shortcut on your Desktop. Click it to run.

**Installation on macOS (both Intel-based MACs and new ones with Apple silicon chips):**

Installing DAMBE by using the Porting Kit (Free):

1. Click 'DAMBE_7.5' on the right and download DAMBEX.msi. Save it in an easily accessible folder (Downloads, Desktop, etc.).
2. Download and install Porting Kit (https://www.portingkit.com/download)
   1) Double-click Porting Kit and drag Porting Kit.app into Applications
   2) Launch Porting Kit to initialize.
   3) You will be presented with a long list of environments. Choose any recent one with "64-bit" in it.
   4) If prompted, allow installation of helper tools (Wine engines, XQuartz, fonts). You may allow Porting Kit to access your 'Download' folder.
3. Install and run DAMBE via Porting Kit
   1) Open Porting Kit. On the left panel are listed "All apps", "Installed", etc.
   2) Click "Add Applications", and Select DAMBEX.msi that you downloaded to install.
   3) Enter "DAMBE" when asked to give a name for the installation. Click "Next".
   4) Porting Kit will ask you to choose the Engine and the operating system. You should choose an engine with "64Bit" in it.
   5) Click "Next" and "Install". This takes about 20-30 minutes. In the middle of it, you may be presented with a 'Wineskin' dialog. Click "Quit". If you accidentally clicked "Install Software", click "Cancel".
   6) You will come to the DAMBE installation dialog. Because the DAMBE installation package includes multiple .exe files, you will be asked to choose the main .exe file. Choose DAMBE.exe.
   7) You finally reach the "Success" dialog. PortingKit will show a clickable icon labelled "DAMBE".
   8) Click DAMBE → the program will start (after a short delay). Test key functions of DAMBE to verify proper operation.
4. (Optional): Run DAMBE without opening Porting Kit
   1) Right-click the installed DAMBE in Porting Kit → Export App (or Create Shortcut)
   2) Place the exported .app in /Applications
   3) Double-click to launch DAMBE independently of Porting Kit.
----------------------------------
The most up-to-date version of DAMBE is distributed through https://dambe.bio.uottawa.ca, where you can also find a teaching manual for 12 computer laboratories (https://dambe.bio.uottawa.ca/software_download/LabManualDAMBE.pdf). However, this site may be turned off during holidays or when some bad computer viruses are circulating.

Feel free to contact me (Prof. Xia, University of Ottawa) at xxia@uottawa.ca if you encounter any problems.
