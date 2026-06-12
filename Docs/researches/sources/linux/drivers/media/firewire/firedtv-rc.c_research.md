# Research: sources/linux/drivers/media/firewire/firedtv-rc.c

## Purpose
Implements optional Linux input-device support for FireDTV remote controls, including keymap setup and AV/C remote code translation.

## Important APIs/Data Structures
- `oldtable` maps older `0x4501..0x451f` and `0x4540..0x4542` device codes.
- `keytable` maps the 2008 remote ranges `0x0300..0x031f` and `0x0340..0x0354`.
- `fdtv_register_rc()`, `fdtv_unregister_rc()`, and `fdtv_handle_rc()` are the exported subsystem hooks declared conditionally in `firedtv.h`.

## Control Flow
Registration allocates an input device, duplicates the mutable keytable into `idev->keycode`, sets key bits, and registers the device. AV/C notification handling calls `fdtv_handle_rc()`, which translates the raw device code to a Linux keycode, reports key press and release, and syncs input events. Unregister cancels remote-control work and unregisters the input device.

## Dependencies
Depends on Linux input core, workqueues, allocation helpers, and the shared FireDTV state. Built only when the Makefile includes it under `CONFIG_DVB_FIREDTV_INPUT`.

## Integration Points
Probe calls `fdtv_register_rc()`, remove calls `fdtv_unregister_rc()`, and `avc_recv()`/remote work in `firedtv-avc.c` provide incoming codes and notification re-registration.

## Risks
Invalid raw codes are ignored after debug logging. `fdtv_unregister_rc()` assumes registration succeeded and `remote_ctrl_dev` is valid. The old and new tables have fixed ranges, so unknown remote revisions need updates.

## Test/Build Signals
Build with `CONFIG_DVB_FIREDTV_INPUT`. Runtime tests should validate input device creation, keymap mutability, code translation for all supported ranges, invalid-code handling, and clean unregister with pending work canceled.
