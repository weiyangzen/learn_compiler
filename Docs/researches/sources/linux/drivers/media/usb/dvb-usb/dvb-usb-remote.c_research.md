# Research: sources/linux/drivers/media/usb/dvb-usb/dvb-usb-remote.c

## Purpose
This file implements remote-control support for dvb-usb devices. It supports both the old dvb-usb legacy input-device model and rc-core devices, including polling work, keymap accessors, registration/teardown, and a shared NEC packet translator.

## Important APIs/Data Structures
- Legacy helpers include `legacy_dvb_usb_get_keymap_index`, `legacy_dvb_usb_getkeycode`, `legacy_dvb_usb_setkeycode`, `legacy_dvb_usb_read_remote_control`, and `legacy_dvb_usb_remote_init`.
- rc-core helpers include `dvb_usb_read_remote_control` and `rc_core_dvb_usb_remote_init`.
- `dvb_usb_remote_init` chooses legacy mode when `rc_map_table` and `rc_query` are present, otherwise rc-core mode when `rc_codes` is present.
- `dvb_usb_remote_exit` cancels polling and unregisters input or rc devices.
- `dvb_usb_nec_rc_key_to_event` translates five-byte NEC-style legacy packets into key events and repeat states.

## Control Flow
Common device init calls `dvb_usb_remote_init` unless global RC polling is disabled. Legacy mode allocates an `input_dev`, installs keymap get/set callbacks, sets key bits, registers the input device, and schedules delayed polling. rc-core mode allocates and registers an `rc_dev`, optionally schedules polling, and skips polling for bulk-mode remotes. Poll workers call the device-provided query callback and reschedule themselves. Exit cancels delayed work and unregisters the chosen device type.

## Dependencies
The file includes `dvb-usb-common.h` and `<linux/usb/input.h>`. It depends on Linux input and rc-core APIs, common module parameter `dvb_usb_disable_rc_polling`, device property remote descriptors, and device-specific query callbacks.

## Integration Points
Device drivers fill `d->props.rc.legacy` or `d->props.rc.core`. DiBUSB and DigiTV use legacy callbacks in this subset, while DTT200U and DTV/DiB0700-style paths can use rc-core. The NEC translator is exported for DiBUSB-style legacy devices.

## Risks
`legacy_dvb_usb_setkeycode` assigns `keymap->keycode` instead of `keymap[index].keycode`, which appears to update the first entry rather than the selected one. Polling has TODO comments about locking and repeat behavior. Global polling disable can be toggled while running, causing workers to return without rescheduling. rc-core bulk mode depends on another completion path delivering events.

## Test/Build Signals
Runtime signals include input or rc device registration, visible keymaps, scheduled polling at the requested interval, correct key press/release/repeat events, clean cancellation on disconnect, and NEC checksum rejection for corrupt packets. Build should export `dvb_usb_nec_rc_key_to_event`.
