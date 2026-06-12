# Research: sources/linux/net/rfkill/rfkill.h

## Purpose
This local header declares private rfkill core-to-input interfaces. It lets `input.c` invoke global rfkill operations implemented in `core.c`, and lets `core.c` initialize or tear down the input handler when configured.

## Important APIs and Data Structures
- Global state operations: `rfkill_switch_all()`, `rfkill_epo()`, `rfkill_restore_states()`, `rfkill_remove_epo_lock()`.
- State queries: `rfkill_is_epo_lock_active()` and `rfkill_get_global_sw_state()`.
- Input lifecycle: `rfkill_handler_init()` and `rfkill_handler_exit()`.

## Control Flow
The header contains declarations only. At runtime, `core.c` calls the input lifecycle functions under `CONFIG_RFKILL_INPUT`, and `input.c` calls global operation helpers when input events are processed by delayed work.

## Dependencies
The declarations use `enum rfkill_type` and `bool`, which are supplied by public rfkill/kernel headers in includers. The header is private to `net/rfkill` and guarded by `__RFKILL_INPUT_H`.

## Integration Points
This file is included by `core.c` and `input.c`. It is the narrow private contract between the rfkill core and the optional input bridge.

## Risks
The prototypes are only valid when the corresponding objects are linked consistently by the Makefile and Kconfig guards. Since it is private, public rfkill drivers should not depend on it; exported driver APIs live in public Linux rfkill headers.

## Test and Build Signals
Build signals include successful rfkill builds with `CONFIG_RFKILL_INPUT=y` and without it. With input enabled, unresolved-symbol checks verify that `input.o` is linked into `rfkill.o` and that `core.c` can call the handler lifecycle functions.
