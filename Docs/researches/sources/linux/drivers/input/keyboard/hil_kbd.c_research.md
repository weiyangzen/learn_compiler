# Research: sources/linux/drivers/input/keyboard/hil_kbd.c

## Purpose
This serio driver supports HP HIL keyboard and pointer devices. It queries device identity records over the HIL bus, configures a Linux input device as either a keyboard or pointer/tablet/mouse, parses HIL packets, and reports key, relative, or absolute events.

## Important APIs/Data Structures
- `struct hil_dev`: input/serio pointers, packet assembly buffer and index, raw ID/RSC/EXD/RNM records, command completion, pointer/keyboard classification, axis/button counts, and pointer button map.
- `hil_kbd_set1`, `hil_kbd_set3`, and `hil_language`: HIL keycode translation and locale data from `<linux/hil.h>`.
- `hil_dev_interrupt()`: assembles bytes into 32-bit HIL packets, distinguishes command responses from poll events, and dispatches to keyboard or pointer handlers.

## Control Flow
Connect allocates state/input, opens the serio port, sends HIL commands to retrieve IDD, RSC, RNM, and EXD records, classifies the device by DID type, sets up keyboard or pointer capabilities, fills input IDs, enables keyboard autorepeat for keyboard devices, and registers input.

Interrupt handling accumulates four bytes per HIL packet. Completed command responses fill the appropriate info record and complete `cmd_done`; completed poll packets go to `hil_dev_handle_kbd_events()` or `hil_dev_handle_ptr_events()`. Keyboard handling supports ASCII, binary, set1, set2, and set3 character types. Pointer handling decodes relative/absolute axes, 8/16-bit resolution, and button states.

## Dependencies
- HIL serio bus (`SERIO_HIL_MLC`/`SERIO_HIL`), Linux input core, completions, HP PCI vendor ID constants, and HIL protocol definitions from `<linux/hil.h>`.

## Integration Points
- Registers serio driver `hil_dev` with aliases for HIL keyboard and mouse.
- Exposes `BUS_HIL` input devices named from the HIL RNM record or default keyboard/pointer names.
- Uses serio writes for command queries and HIL keyboard autorepeat enable.

## Risks
- Combo devices with both keyboard buttons and axes are explicitly unsupported.
- Packet assembly assumes HIL records terminate with command packets and resets on malformed packets; noisy buses can lose state.
- Pointer button mapping has fixed transformations, including mouse button swap, and may not fit all HIL peripherals.
- Some optional tablet auto-adjust behavior is compile-time disabled unless macros are defined.

## Test/Build Signals
- Build requires serio, input, HIL protocol headers, and completion support.
- Runtime validation should confirm successful IDD/RSC/RNM/EXD query completions, correct keyboard locale/keyset mapping, pointer axis ranges, button mapping, and clean disconnect cleanup.
