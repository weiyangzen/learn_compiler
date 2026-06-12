# Research: sources/linux/drivers/input/mouse/logips2pp.c

## Purpose

`logips2pp.c` implements Logitech PS/2++ and PS2T++ extensions for selected Logitech mice and touchpads. It detects model IDs through Logitech-specific command sequences, enables extended packets when supported, reports extra buttons and wheels, and exposes a SmartScroll sysfs control.

## Important APIs/Data Structures

- `ps2pp_detect()` is the psmouse protocol detection/setup entry point.
- `ps2pp_process_byte()` decodes standard PS/2 packets and Logitech extended packet classes.
- `ps2pp_cmd()` sends sliced Logitech commands via `ps2_sliced_command()` plus poll.
- `struct ps2pp_info` maps model number to kind and feature bits.
- Feature flags include wheel, horizontal wheel, side/extra/task/navigation buttons.
- `psmouse_attr_smartscroll` controls SmartScroll via sysfs.

## Control Flow

Detection sends a Logitech query sequence, derives model and button count from returned bytes, looks up model metadata, and tries the PS2++ enable sequence. TouchPad 3 uses special RAM/protocol writes; other devices use magic knocks `0x39` and `0xDB`. If extended protocol is confirmed and `set_properties` is true, setup installs the packet handler, packet size, optional 800 dpi resolution handler, disconnect cleanup, SmartScroll sysfs attribute, and input capabilities based on model features. Runtime packet handling recognizes extended packet signatures, reports extra wheel/button events by subtype, falls back to standard packet reporting otherwise, and syncs input.

## Dependencies

The file depends on bitops, input, serio, libps2, psmouse core helpers, and the attribute macros from `psmouse.h`. It includes `logips2pp.h`.

## Integration Points

`psmouse-base.c` registers `ps2pp_detect()` under `PSMOUSE_PS2PP` when `CONFIG_MOUSE_PS2_LOGIPS2PP` is enabled. Standard psmouse reporting helpers are reused for base buttons/motion. Sysfs cleanup is performed by the protocol-specific disconnect callback installed into `psmouse`.

## Risks

Model support is table-driven; unknown models log a warning and usually fall back. Some enable sequences intentionally send undocumented commands, so ordering is sensitive. SmartScroll sysfs creation failure aborts protocol setup after detection. Extended packet subtype handling is incomplete by design, and unsupported subtype packets are only debug-logged. The 800 dpi path bypasses generic resolution handling for high requested values.

## Test/Build Signals

Build depends on `CONFIG_MOUSE_PS2_LOGIPS2PP`. Runtime signals include warnings for unknown Logitech model IDs, sysfs attribute creation errors, and debug logs for unhandled PS2++ packets. Hardware validation should cover model identification, side/extra/task/back/forward buttons, vertical/horizontal wheel events, SmartScroll toggling, reconnect/disconnect sysfs cleanup, and fallback to standard PS/2 for unsupported models.
