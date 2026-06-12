# Research: sources/linux/include/uapi/linux/input.h

## Purpose
Defines the evdev ioctl ABI, input_event and device identity structures, absolute-axis metadata, keymap/mask controls, force-feedback effect payloads, and bus/vendor constants.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_INPUT_H`, 82 object-like macros, 12 function-like macros, 15 named struct/union declarations, 0 enum declarations. Named structures/unions: `input_event`, `input_id`, `input_absinfo`, `input_keymap_entry`, `input_mask`, `ff_replay`, `ff_trigger`, `ff_envelope`, `ff_constant_effect`, `ff_ramp_effect`, `ff_condition_effect`, `ff_periodic_effect`, `ff_rumble_effect`, `ff_haptic_effect`, `ff_effect`. Enum namespaces: none. Function-like helper macros: `EVIOCGNAME(len)`, `EVIOCGPHYS(len)`, `EVIOCGUNIQ(len)`, `EVIOCGPROP(len)`, `EVIOCGMTSLOTS(len)`, `EVIOCGKEY(len)`, `EVIOCGLED(len)`, `EVIOCGSND(len)`, `EVIOCGSW(len)`, `EVIOCGBIT(ev,len)`, `EVIOCGABS(abs)`, `EVIOCSABS(abs)`. Dominant constant families: `FF` (27), `BUS` (24), `MT` (5), `input` (4), `ID` (4), `EVIOCGKEYCODE` (2), `EVIOCSKEYCODE` (2), `EV_VERSION` (1).

Representative constants and aliases:
- `input_event_sec` = `time.tv_sec`
- `input_event_usec` = `time.tv_usec`
- `input_event_sec` = `__sec`
- `input_event_usec` = `__usec`
- `EV_VERSION` = `0x010001`
- `EVIOCSMASK` = `_IOW('E', 0x93, struct input_mask)`
- `BUS_HOST` = `0x19`
- `FF_CONSTANT` = `0x52`
- `FF_GAIN` = `0x60`
- `FF_AUTOCENTER` = `0x61`
- `FF_MAX_EFFECTS` = `FF_GAIN`
- `FF_MAX` = `0x7f`
- `FF_CNT` = `(FF_MAX+1)`
- `INPUT_KEYMAP_BY_INDEX` = `(1 << 0)`

## Control Flow
User space reads input_event records from evdev fds and uses EVIOC* ioctls to query identity, capabilities, names, absolute axes, masks, grabs, force-feedback slots, and clock selection.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<sys/time.h>`, `<sys/ioctl.h>`, `<sys/types.h>`, `<linux/types.h>`, `"input-event-codes.h"`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
Input drivers, evdev, libinput, SDL, desktop stacks, force-feedback devices, and hardware identification code depend on these layouts.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
time_t compatibility changes input_event layout, ioctl sizes encode structure layout, variable-length EVIOC* queries need caller-provided buffers, and force-feedback unions depend on effect type.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
Input selftests, evtest/libinput builds, 32-bit and 64-bit header checks, ioctl number validation, and force-feedback smoke tests are key signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
