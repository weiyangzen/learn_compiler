# Research: sources/linux/include/uapi/linux/input-event-codes.h

## Purpose
Publishes the evdev numeric namespace for input properties, event types, synchronization codes, keys/buttons, relative/absolute axes, switches, LEDs, sounds, repeat controls, force-feedback, and status events.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_INPUT_EVENT_CODES_H`, 795 object-like macros, 0 function-like macros, 0 named struct/union declarations, 0 enum declarations. Named structures/unions: none. Enum namespaces: none. Function-like helper macros: none. Dominant constant families: `BTN_TRIGGER` (42), `KEY_FN` (22), `SW` (21), `KEY_NUMERIC` (18), `ABS_MT` (15), `LED` (13), `BTN_TOOL` (12), `KEY_CAMERA` (11).

Representative constants and aliases:
- `INPUT_PROP_POINTER` = `0x00`
- `INPUT_PROP_DIRECT` = `0x01`
- `INPUT_PROP_BUTTONPAD` = `0x02`
- `INPUT_PROP_SEMI_MT` = `0x03`
- `INPUT_PROP_TOPBUTTONPAD` = `0x04`
- `KEY_STOPCD` = `166`
- `KEY_DIRECTORY` = `0x18a`
- `KEY_MACRO3` = `0x292`
- `SND_MAX` = `0x07`
- `SND_CNT` = `(SND_MAX+1)`
- `SND_PROFILE_SILENT` = `0x00`
- `SND_PROFILE_VIBRATE` = `0x01`
- `SND_PROFILE_RING` = `0x02`
- `INPUT_PROP_POINTING_STICK` = `0x05`

## Control Flow
Input drivers emit type/code/value triples using these constants; user space decodes input_event records by looking up the event type and code.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: none. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
evdev, libinput, X/Wayland input stacks, keyboard/mouse/gamepad drivers, udev hwdb, and test tools consume this stable code table.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Numeric stability is essential; aliases and high sparse ranges are intentional, so consumers must not compact or reorder the namespace.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
Input subsystem builds, libinput/evtest compatibility, generated keymap tests, and checks that *_MAX/*_CNT remain consistent are important signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
