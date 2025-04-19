# Check if you have other programs open
Many programs require direct disc access, such as video and audio rippers, as well as device filters. Examples may include (but not limited to) MakeMKV, various SlySoft, Redfox, and DVDFab software, disc cloning and emulation software, etc.

Usually only one program can have direct disc access at a time, so make sure you do not have anything else running in the background.

# When you try to dump discs via a remote connection, such as RDP
By default, Windows is configured to prevent direct access to any storage device, including your optical drive.

To allow direct access to storage devices via remote connection, you need to change [the appropriate Group Policy Object](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-removablestorage#removable_remote_allow_access) (GPO):
1. Open Local Group Policy Editor:

   * Open Run dialog window using <kbd>Win</kbd>+<kbd>R</kbd> (or <kbd>Win</kbd>+<kbd>X</kbd>/right-click on Start button in Task Bar, then `Run`), then type `gpedit.msc`<br/>
     ![](https://private-user-images.githubusercontent.com/36445/298506145-70f77a99-fd74-4dff-bb84-3032c20c8218.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDUwNzA1OTgsIm5iZiI6MTc0NTA3MDI5OCwicGF0aCI6Ii8zNjQ0NS8yOTg1MDYxNDUtNzBmNzdhOTktZmQ3NC00ZGZmLWJiODQtMzAzMmMyMGM4MjE4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDE5VDEzNDQ1OFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWVhNjIxYTAwNDNiOWEyYjBmYTEzNjVhODg3MDk5MmMyNDc4OTc3NjdjMDA2NzJiNThmODEzNTMyZGNkYjJiZDcmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.8a-WQfgDwX-JoSFt7ZrTBYghqFXf00_s-DK6oQou3io)<br/><br/>
     ![](https://private-user-images.githubusercontent.com/36445/298504887-ff47f5e5-581b-4286-8607-de69a7efc4b7.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDUwNzA1OTgsIm5iZiI6MTc0NTA3MDI5OCwicGF0aCI6Ii8zNjQ0NS8yOTg1MDQ4ODctZmY0N2Y1ZTUtNTgxYi00Mjg2LTg2MDctZGU2OWE3ZWZjNGI3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDE5VDEzNDQ1OFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTQ4MWUzNTA2M2IxODJiZTcyZWY5Mjk3MDFkM2RmNGVlYTc3ZmRkMDBiYTEyNzVjZTI1ZGZiZDlmZWVjMjk5ZDQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.IbEFT0zc0JruRA_Gr4s3eb6WaEY8eLqq-Z5DueZvg2o)

   * Or simply use Start menu to search for `gpedit.msc` or `Edit group policy`

1. Using the object tree on the left side, navigate to `Computer Configuration` > `Administrative Templates` > `System` > `Removable Storage Access`
1. Change `All Removable Storage: Allow direct access in remote sessions` policy to `Enabled`
   ![](https://private-user-images.githubusercontent.com/36445/298507037-3afe73d9-1078-43f6-8a91-687b5b59fc36.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDUwNzA1OTgsIm5iZiI6MTc0NTA3MDI5OCwicGF0aCI6Ii8zNjQ0NS8yOTg1MDcwMzctM2FmZTczZDktMTA3OC00M2Y2LThhOTEtNjg3YjViNTlmYzM2LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDE5VDEzNDQ1OFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPThlNGRmZjVhNzY1YzU2MThkZTM0Zjc1ODYwOWQ2ZDcyNWI5NjI2ODFlYTNkYzFhNzAxNTEyNDQxMWQ3YTJmNWUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.aeW06O20ujQVc__23vy9f9iypwSDfoigKT5EY4JNY6E)

# Linux-specific issues

Some distributions deny direct device access, and you have to manually add your user account to appropriate group to get it

1. Check permissions on `/dev/sr*` devices
   <pre lang="plain" class="notranslate"><code>myuser@mypc:~$ ls -l /dev/sr*
   brw-rw----+ 1 root cdrom 11, 0 Feb  2 21:54 /dev/sr0</code></pre>
   where `cdrom` group is assigned for optical media access
1. Add your user to the appropriate group, then reboot (logging out may or may not be sufficient)
    <pre lang="plain" class="notranslate"><code>myuser@mypc:~$ sudo usermod -a -G cdrom myuser</code></pre>
1. Check that your user is in fact present in the group
   <pre lang="plain" class="notranslate"><code>myuser@mypc:~$ groups
   myuser wheel cdrom</code></pre>