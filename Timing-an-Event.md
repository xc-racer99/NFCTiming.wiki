## On the WhyJustRun site
Before using the app, you need to create the event and courses on the WhyJustRun (WJR) site.  Please note that you cannot create events nor courses from the NFC Timing app.

## Setting up in the app
You will need an Internet connection when setting up the event, but not when actually timing the event.
<img src="https://github.com/xc-racer99/NFCTiming/raw/wiki/Screenshot_2019-04-13-11-36-19.png" height="480px">

* Make sure you're on the "Event Setup" screen as highlighted in the bottom row.
* Click on "Get Clubs" to fetch a list of clubs from the WJR site.
* Use the picker on the right hand side to select your club.
* The above should be remembered and only needs to be done on the first setup.
* Click on "Get Events" to download a list of events by your club. 
* Select the event you're timing using the picker on the right.
* Hit "Download Start List"
* Now is a good time to update the WJR user database by clicking on the "Update WJR Database" button.  This downloads a list of all WJR registrants and ensures there aren't any issues when uploading results afterwards.  This takes a bit of time, so don't be worried.

## Timing an event
* Once an event is selected, you can start swiping NFC tags right away regardless of which screen you are on.
* The "Start List" pane will have a list of everyone that has pre-registered online and their course.  You can change people's courses or add new competitors here.

<img src="https://github.com/xc-racer99/NFCTiming/raw/wiki/Screenshot_2019-04-13-11-44-29.png" height="480px">
<img src="https://github.com/xc-racer99/NFCTiming/blob/wiki/Screenshot_2019-04-13-11-44-34.png" height="480px">

* The "Results" pane will have a list of everyone's results.  It can be sorted in several ways using the picker in the top right corner.

<img src="https://github.com/xc-racer99/NFCTiming/blob/wiki/Screenshot_2019-04-13-11-45-43.png" height="480px">

* When an NFC tag is swiped for someone going out to their start, a list of all competitors shows up.  Clicking on someone's name will bring up a confirm start screen.

<img src="https://github.com/xc-racer99/NFCTiming/raw/wiki/Screenshot_2019-04-13-11-47-13.png" height="480px">
<img src="https://github.com/xc-racer99/NFCTiming/raw/wiki/Screenshot_2019-04-13-11-47-47.png" height="480px">

* When an NFC tag is swiped for someone that has already finished, the device will bing and the person will automatically have their time recorded and their status set to OK.  If they say that they DNF'ed or MP'ed, you will need to find their name in the "Results" pane and switch their status.

<img src="https://github.com/xc-racer99/NFCTiming/raw/wiki/Screenshot_2019-04-13-11-49-17.png" height="480px">

### Multiple courses or multiple people using the same tag sequentially
* The app can handle people doing multiple courses.  When the tag is swiped and the competitor is selected for a second time, the course will default to the first course they haven't done.  Note that the person will show up on the start and finish panes multiple times.  While the app supports multiple times on the same course, only one of the times will be uploaded with the results.

<img src="https://github.com/xc-racer99/NFCTiming/raw/wiki/Screenshot_2019-04-13-11-58-56.png" height="480px">

* If there is a shortage of NFC tags at the event, multiple people can use the same NFC chip by going one after the other.  The app doesn't support the same tag being used for multiple people going together in a group.

## Uploading results
Note that you need Internet connectivity to upload the results.
* When the event is finished, go to the "Results" pane and click on "Upload Results".
* When prompted, type in your WJR username password.  Note that you need to have permissions for the event, the same as if you were manually typing in the results through the WJR interface.
* When uploading succeeds or fails, a message will pop up informing you what happened.

<img src="https://github.com/xc-racer99/NFCTiming/raw/wiki/Screenshot_2019-04-13-11-54-46.png" height="480px">

## Exporting results
Since v1.1.103, there is an IOF xml (version 3.0) export method.  This is available from the menu (often the three little dots in the top-right of the screen, but it may be available via the menu button if your device has one).  It opens the Android "Share" menu which allows you to send the file via Bluetooth, open it with your email program as an attachment, etc.  The list of applications here will depend on what you have installed.