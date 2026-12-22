# AviUtl2 Windows Animation Tools

A collection of AviUtl2 Lua scripts for recreating Windows interface animations, notifications, and boot visuals.

Copy the `.anm2` / `.obj2` files you want into your AviUtl2 script folder (`C:\ProgramData\AviUtl2\Script\`), then reload scripts or restart AviUtl2.

## Tools

These tools are to be placed inside `C:\ProgramData\AviUtl2\Script`

### `AutoNotif.anm2` 
Positions and animates notification cards as a Windows-style notification stack.
- Windows 8, Windows 10, and Windows 11 notification animation styles
- Auto stacking with adjustable margins, padding, spacing, taskbar offset, and reverse order
- Animated push and optional smooth stack slide-down reflow
- Windows 11 shadow gap fix when using notifications with a shadow (disabled when using Power Saving Mode or disabling Transparency)
- Per-notification click exit animation (press, hold, dismiss)
- Independent **Enable Enter Animation** / **Enable Exit Animation** toggles
- **Attached to Screen Edge** option for Windows 8.1–Windows 10 versions pre-1607 style placement


### `Windows Boot Spinner.obj2`
Animated Windows boot spinner object rendered with the Segoe Boot Semilight glyphs.
- Windows 8–10 and Windows 11 spinner styles
- Size, speed, color, and center offset controls
- Corrects the condensed-font issue so the spinner is not thin/squished
- Properly centered and looped across all valid spinner frames

### `WindowAnimator.anm2`
Window open/close animation simulator for an object layer.
- Styles: Windows Vista/7, 8.x, 10 Beta versions, 10, 11, and KDE Plasma
- Adjustable open/close durations
- Simulates window movement, scaling, rotation, depth, and transparency per style

### `AutoPlayer.anm2`
Automatic vertical grid layout for stacked cards/items.
- Measures the visible height of each item rather than its canvas size
- Stacks same-script layers vertically with configurable padding
- Moves overflowing items into additional columns
- Includes enter slide/fade animation controls

### `AutoPlayerOverflowFix.anm2`
Overflow-handling variant of `AutoPlayer.anm2`.
- Uses cached/binary-search height measurement for better performance
- Allows items to extend slightly below the screen before wrapping to a new column
- Same stacking and enter/fade behavior as AutoPlayer

## Suggestions & Additions

Want to contribute an addition, report an issue, or suggest a new animation/tool? Message me:

- **Discord:** `@yukimiinato`
- **Email:** [indertejus@gmail.com](mailto:indertejus@gmail.com)


## Disclaimer

The tools that I will be maintaining here will be vibecoded. If you don't like it, don't use it. I'll put some effort when learning lua, till then, its vibecoded as hell. 
I do not earn anything from making these tools, nor from making czes. So yeah.
