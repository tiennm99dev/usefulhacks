---
title: Rescue files from Google Drive’s Lost and Found before you disconnect
tags: [google, backups]
draft: true
---

When Drive for desktop can’t upload a file, it may put a copy in a local **Lost and Found** folder. It’s not the Trash in Google Drive. Disconnecting your account deletes that folder, so copy out anything you need first.

1. **Open Lost and Found.** If Drive for desktop showed a sync error, use the folder link in the notification. If the notification is gone, open the folder manually:
   - **Windows:** Paste `%LOCALAPPDATA%\Google\DriveFS\lost_and_found` into File Explorer’s address bar and press Enter.
   - **Mac:** In Finder, press **Shift + Command + G**, enter `~/Library/Application Support/Google/DriveFS/lost_and_found`, and press Return.
2. **Copy the files somewhere safe.** Look inside the numbered account folders. Copy the files you need to a local folder outside Google Drive’s sync folders or to an external drive. Open the copies to make sure they work before disconnecting.
3. **Upload the recovered copies after reconnecting.** If a file with the same name is already in Drive, compare the two versions before replacing either one. Check [Drive on the web](https://drive.google.com/) to make sure the recovered copies made it to the cloud.

[Google Drive Help: Files moved to Lost & Found](https://support.google.com/drive/answer/2565956?hl=en#LostNFound)
