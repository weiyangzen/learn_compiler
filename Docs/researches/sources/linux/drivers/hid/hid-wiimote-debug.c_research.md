# Research: sources/linux/drivers/hid/hid-wiimote-debug.c

## Purpose
This file adds debugfs support for the Wiimote driver. It exposes EEPROM reads and data-report-mode inspection/control so developers can inspect device memory and force or unlock protocol report modes while debugging Wiimote devices.

## Important APIs/Data Structures
- `struct wiimote_debug` stores the owning `wiimote_data` and debugfs dentries.
- `wiidebug_eeprom_read()` implements a bounded debugfs read that issues Wiimote EEPROM read commands.
- `wiidebug_drm_show()` reports the current data reporting mode by name.
- `wiidebug_drm_write()` parses a mode name or hexadecimal value, sends `wiiproto_req_drm()`, and optionally sets `WIIPROTO_FLAG_DRM_LOCKED`.
- `wiidebug_init()` and `wiidebug_deinit()` are called by the core driver when debugfs support is compiled in.

## Control Flow
Initialization allocates a debug object, creates `eeprom` and `drm` files under the HID device debug directory, and stores the pointer in Wiimote state. EEPROM reads acquire the synchronous command mutex, set up a pending read command, send an EEPROM read request at the file offset, wait for completion, copy the resulting bytes to userspace, and advance the offset. DRM reads snapshot `state.drm` under the spinlock and print a mapped name. DRM writes copy a short userspace string, resolve it to a known report mode or numeric value, clear the lock, request the mode, and relock if the requested mode is not `NULL`.

## Dependencies
- Requires debugfs, seq_file, uaccess, spinlocks, and the Wiimote core request/command helpers declared in `hid-wiimote.h`.
- Operates on the `wiimote_data` state fields owned by `hid-wiimote-core.c`.

## Integration Points
- Created and removed by `wiimote_hid_probe()` and `wiimote_destroy()`.
- Shares the same synchronous command path as normal extension detection and battery/status reads.
- The `drm` debugfs file can override the core's automatic data reporting mode selection until unlocked with `NULL`.

## Risks
- Debugfs writes can force report modes incompatible with active modules, which can suppress or misroute input data.
- EEPROM reads are limited to 16 bytes per operation and depend on command completion; device stalls surface as `-EIO`.
- The debug object is removed during device teardown, so callbacks depend on debugfs lifetime rules preventing use after removal.

## Test/Build Signals
- Build signal: this file is only active with `CONFIG_DEBUG_FS`; otherwise inline stubs in the header replace it.
- Runtime signal: supported devices should gain `eeprom` and `drm` entries under the HID debug directory.
- Behavioral signal: reading `drm` should print known names such as `K`, `KAIE`, or `SKAI1`; reading `eeprom` should return up to 16 bytes unless the command times out.
