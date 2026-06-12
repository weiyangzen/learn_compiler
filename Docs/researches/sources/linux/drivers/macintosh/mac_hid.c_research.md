# Research: sources/linux/drivers/macintosh/mac_hid.c

## Purpose
`mac_hid.c` implements legacy Macintosh mouse button 2/3 emulation through the input subsystem. It lets configurable keyboard keys generate middle and right mouse button events.

## Important APIs/Data Structures
- `mac_hid_emumouse_dev` is a synthetic input device advertising mouse buttons and relative axes.
- `mac_hid_emumouse_handler` filters all key-capable input devices.
- Sysctls under `dev/mac_hid` control `mouse_button_emulation`, `mouse_button2_keycode`, and `mouse_button3_keycode`.
- `mac_hid_toggle_emumouse()` starts or stops emulation when the sysctl value changes.

## Control Flow
Module init registers sysctls only. When userspace writes `1` to `mouse_button_emulation`, the driver allocates/registers the emulated mouse and registers an input handler. The handler connects to key-capable devices except the synthetic mouse itself. Its filter maps configured key press/release events to `BTN_MIDDLE` or `BTN_RIGHT` and syncs the synthetic device. Disabling unregisters the handler and device.

## Dependencies
It depends on input core, sysctl/proc handlers, ADB input IDs, and memory allocation helpers. Lockdep classes are assigned to avoid false recursion reports for the synthetic input device.

## Integration Points
User configuration is through `/proc/sys/dev/mac_hid/*`. Event integration is through the input handler/filter path and the synthetic input device named `Macintosh mouse button emulation`.

## Risks
Changing keycode sysctls while emulation is active is not separately synchronized with filter execution. Invalid values can be written for keycodes because `proc_dointvec` is unconstrained. The file comment notes this legacy feature was intended to be replaced by userspace uinput.

## Test/Build Signals
Build signal is successful input/sysctl module compilation. Runtime validation includes sysctl registration, toggling emulation without leaks, seeing the synthetic input device, and confirming configured key events produce middle/right button events without binding to itself.
