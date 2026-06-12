# Research: sources/linux/drivers/input/mouse/atarimouse.c

## Purpose
`atarimouse.c` exposes the Atari mouse on Linux/m68k through the input subsystem. Low-level keyboard-controller handling is done elsewhere; this driver configures mouse mode and translates incoming relative mouse bytes into input events.

## Important APIs/Data Structures
- `mouse_threshold` is a module parameter array controlling IKBD mouse thresholds.
- `atamouse_interrupt(char *buf)` is installed as `atari_input_mouse_interrupt_hook`.
- `atamouse_open()` configures IKBD relative mouse mode and installs the hook.
- `atamouse_close()` disables IKBD mouse reporting and removes the hook.
- `atamouse_dev` is the singleton input device.

## Control Flow
Module init verifies Atari hardware, initializes the Atari keyboard layer, allocates and registers an input device with relative axes and three buttons. On open, the driver sets top-origin Y mode, applies thresholds, enables relative positioning, and registers the interrupt hook. Each hook call extracts buttons from `buf[0]`, motion from `buf[1]` and `buf[2]`, reports `REL_X`, `REL_Y`, and button states, then syncs. Close disables mouse reporting and clears the hook; module exit unregisters the input device.

## Dependencies
The file depends on Atari m68k architecture support, including `MACH_IS_ATARI`, `ATARIHW_PRESENT(ST_MFP)`, `atari_keyb_init()`, IKBD helper functions, and `atari_input_mouse_interrupt_hook`. It uses the Linux input subsystem and is built by `CONFIG_MOUSE_ATARI`.

## Integration Points
The main integration point is the architecture keyboard/IKBD path that invokes `atari_input_mouse_interrupt_hook`. The user-visible integration is a `BUS_HOST` input device named `"Atari mouse"`.

## Risks
The driver assumes a singleton Atari mouse and global hook. Incorrect button bit mapping or optional joystick-button handling can misreport middle/right buttons. Threshold module parameters directly affect movement delivery. Hardware checks must prevent registration on non-Atari systems.

## Test/Build Signals
Build signal is successful m68k Atari compilation. Runtime signals include `atari_keyb_init()` success, input device registration, hook activity only while the input device is open, correct relative motion, and clean unregister on module exit.
