# How to convert JavaScript apps to desktop apps?

1) Download the `NW.js SDK` for your OS and machine architecture. https://nwjs.io/downloads/

2) Extract the `NW.js SDK` file.

3) Download `game-off-2026-nw` via `Code -> Download ZIP`.

4) Extract the `game-off-2026-nw` zip file. 

5) Transfer the contents of the `nwjs-sdk-v` folder to its `NW.js SDK` equivalent whose `v` in `nwjs-sdk-v` would indicate its version. As of this writing, we've tested the following to work successfully:

`nwjs-sdk-v0.121.0-win-x64.zip`

`nwjs-sdk-v0.121.0-linux-x64.tar.gz`

`nwjs-sdk-v0.113.0-osx-x64.zip` (Mac OS Version 12)

6) Inside the `NW.js SDK`'s `nwjs-sdk-v` folder...

On Windows: run `nw.exe`

On Linux via the Terminal: `./nw`

On Mac OS via the Terminal: `./nw`

## DEV NOTES

### 1) 20261204-20261205; 

I couldn't get [Electron](https://www.electronforge.io/) to install on LUBUNTU 20.04. 

`sudo npm install electron`

I kept on getting the error code: `UNABLE_TO_GET_ISSUER_CERT_LOCALLY`. 

I also found that [Electron Builder](https://apps.microsoft.com/detail/9n928m2kb6gc?hl=en-US&gl=PH), even the demo version, now requires a fee on Windows. The builder costs 950PHP. Without any helpful guides to even solve my current problem, I looked for another tool to convert my JavaScript app to a desktop app.

I checked out available engines like Unity using Google, and was reminded of Godot because of the "People also search for" panel on the right. I've seen Godot engine being used at [Game Off](https://itch.io/jam/game-off-2026), but it was one more engine to learn. Just like with Java, I'd need to rewrite the code from the start.

So I asked Google AI about "what is the status of javascript games on steam," and received the following answer:

> Desktop Wrappers: According to SteamDB, over 6,500 Steam titles run on NW.js and more than 1,800 use Electron.

This led me to verifying [NW.js](https://nwjs.io/). I was also able to find a tutorial for the Windows OS.

I downloaded the [SDK (v0.121.0) for Windows x64](https://nwjs.io/) and created the [package.json](https://github.com/usbong/game-off-2026-nw/blob/main/html_application/package.json) file, which I also updated accordingly.

The end result is that I've gotten my JavaScript app running on Windows 11 Pro, but not on a Windows 7 Ultimate machine. 

<img src="https://github.com/usbong/game-off-2026-nw/blob/main/screenshots/nwWorks20261205T1538.png" width="60%" height="60%">

### 2) 20261207; 

I've gotten the NW.js to run Wacky Boxers on a LUBUNTU 20.04 Lenovo ideapad 100 laptop, although it threw some errors/warnings.

<img src="https://github.com/usbong/game-off-2026-nw/blob/main/screenshots/nwWorksWackyBoxersLubuntu20Dot04V20261207.jpg" width="60%" height="60%">

Also, with only 2GB System Memory and an Intel(R) Celeron(R) CPU N2940 @1.83GHz, it moved noticeably slowly. But this was true even for the browser version, unlike the much less graphically intense [Usbong Calculator app](https://github.com/usbong/calc-nw/).

<img src="https://github.com/usbong/game-off-2026-nw/blob/main/screenshots/nwWorksWackyBoxersLubuntu20Dot04RunsDespiteTerminalMessagesV20261207.jpg" width="100%" height="100%">

### 2) 20261208; 

I've tested NW.js to be able to run Wacky Boxers on a MacBook with a Mac OS version that is earlier than the current `13.0`.

According to Google AI, `NW.js v0.113.0` could run on `Mac OS version 12`.

> NW.js v0.113.0 (and earlier) can run on macOS versions prior to 13.0.

https://dl.nwjs.io/v0.113.0/

Furthermore, I had to allow the app to be openable using this command, as advised by users on [apple.stackexchange.com](https://apple.stackexchange.com/questions/202169/how-can-i-open-an-app-from-an-unidentified-developer-without-using-the-gui).

> xattr -dr com.apple.quarantine "nwjs.app"

I note that the app runs slowly on fullscreen mode and has a margin at the bottom, unlike when it's unmaximized.

<img src="https://github.com/usbong/game-off-2026-nw/blob/main/screenshots/nwWorksWackyBoxersMacOSVersion12-V20261208.png" width="60%" height="60%">

# Additional Note

We've also tested the app to run on Windows 7 Ultimate using `nwjs-sdk-v0.72.0-win-x64`, an earlier version of `NW.js`, as advised by Google AI:

> NW.js v0.72.0 is the last official version that supports Windows 7.

https://dl.nwjs.io/v0.72.0/

<img src="https://github.com/usbong/game-off-2026-nw/blob/main/screenshots/nwWackyBoxersWin7UltimateV20261208.png" width="60%" height="60%">

The app does run rather slowly, but slightly faster than on the LUBUNTU 20.04 Lenovo ideapad 100 laptop based on the movement of Red's mouth at the start as well as the movement of the boxers during the actual fight.

## Related link

1) https://philnits.org/

## Open Source Software License

Copyright 2026 USBONG

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0
  
Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

@company: USBONG<br/>
@author: SYSON, MICHAEL B., et al.<br/>
@website address: http://www.usbong.ph<br/>
