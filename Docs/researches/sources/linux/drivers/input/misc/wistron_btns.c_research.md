# Research: sources/linux/drivers/input/misc/wistron_btns.c

## Purpose
Legacy Wistron laptop hotkey/LED driver. It calls a BIOS interface to read queued hotkey events, control Wi-Fi/Bluetooth state, and expose mail/Wi-Fi LEDs.

## Important APIs/Data Structures
The low-level BIOS path maps the BIOS signature/entry point and calls it via `call_bios()` using `struct regs`. Numerous DMI-selected sparse keymaps describe scancodes and special `KE_WIFI`/`KE_BLUETOOTH` entries. Global state tracks selected keymap, radio availability, LED presence, input device, and polling cadence.

## Control Flow
Module init selects a keymap from DMI or module parameter, maps BIOS memory, registers a platform driver, and creates a platform device. Probe attaches to BIOS, reads CMOS queue address and default radio states, registers LEDs, sets up sparse-keymap input polling, and starts reporting. Polling reads the CMOS queue length, pops BIOS events, dispatches known scancodes, toggles radio state for special entries, and increases polling rate after recent activity. Suspend disables radios and suspends LEDs; resume restores state and flushes stale BIOS events. Remove unregisters input/LEDs and detaches BIOS.

## Dependencies
Depends on x86-style BIOS memory mapping and inline 32-bit assembly, DMI, sparse-keymap, input polling, CMOS access, platform devices, and LED classdevs.

## Integration Points
Module parameters `force` and `keymap` control probing. DMI tables bind many Acer/Fujitsu/Medion/AOpen models. LEDs are exposed as `wistron:green:mail` and `wistron:red:wifi`.

## Risks
Calling firmware with interrupts/preemption disabled is fragile and architecture-specific. Unknown systems need `force=1` and may produce unmapped scancodes. Global state prevents multiple devices. BIOS/CMOS queue handling can drop stale events intentionally on open/resume.

## Test/Build Signals
Build requires the supported architecture/toolchain for the inline BIOS call. Runtime checks include DMI/keymap selection, BIOS signature mapping, hotkey scancode reporting, Wi-Fi/Bluetooth toggling, LED brightness changes, polling rate changes, and suspend/resume restoration.
