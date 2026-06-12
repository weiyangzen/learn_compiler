# Research: sources/linux/net/rfkill/input.c

## Purpose
This file connects input-layer rfkill keys and switches to the rfkill core. It translates WLAN/Bluetooth/UWB/WiMAX/RFKILL key presses and the `SW_RFKILL_ALL` switch into delayed, rate-limited global rfkill operations.

## Important APIs and Data Structures
- `enum rfkill_input_master_mode` controls what an ON transition of `SW_RFKILL_ALL` means: unlock, restore, or unblock all.
- `rfkill_master_switch_mode` is a module parameter selecting that behavior.
- `rfkill_op_work` is delayed work that executes pending global or per-type operations.
- `rfkill_sw_pending` and `rfkill_sw_state` bitmaps coalesce per-type toggle requests.
- `struct input_handler rfkill_handler` registers the event, connect, start, and disconnect callbacks.

## Control Flow
Input events enter `rfkill_event()`. Key press events schedule a per-type toggle, while `SW_RFKILL_ALL` schedules either the configured master operation when asserted or emergency power-off when deasserted. Scheduling is protected by `rfkill_op_lock` and rate-limited by `RFKILL_OPS_DELAY`, except EPO can bypass the limiter.

The delayed worker first handles pending global operations such as EPO, restore, unlock, or unblock-all. If no EPO lock is active, it then processes pending per-type toggles by reading and clearing bitmap state and calling `rfkill_switch_all()`. Connect/start logic registers input handles and immediately inspects current switch state for devices that expose `SW_RFKILL_ALL`.

## Dependencies
The file depends on Linux input handler APIs, delayed work, module parameters, and the local rfkill core functions declared in `rfkill.h`. It is built only when `CONFIG_RFKILL_INPUT` is selected.

## Integration Points
`core.c` calls `rfkill_handler_init()` during rfkill subsystem init and `rfkill_handler_exit()` during exit. The input handler matches devices exposing rfkill-related key bits or `SW_RFKILL_ALL`. It calls core global helpers to apply state changes to registered rfkill devices.

## Risks
Global operations intentionally take precedence over normal toggles; repeated hotkey events can coalesce, so intermediate toggles may not be individually observable. EPO lock suppresses normal toggles until removed/restored. The master switch module parameter changes semantics significantly and invalid values fail handler initialization.

## Test and Build Signals
Build signals require `CONFIG_INPUT` compatibility and successful linkage into `rfkill.o`. Runtime tests should inject `KEY_WLAN`, `KEY_BLUETOOTH`, `KEY_RFKILL`, and `SW_RFKILL_ALL` events, verify rate limiting/coalescing, and confirm EPO bypasses the limiter and blocks normal toggles until unlocked.
