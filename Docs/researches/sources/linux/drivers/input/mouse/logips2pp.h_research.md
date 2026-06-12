# Research: sources/linux/drivers/input/mouse/logips2pp.h

## Purpose

`logips2pp.h` declares the Logitech PS/2++ detection hook for the psmouse core.

## Important APIs/Data Structures

- `ps2pp_detect(struct psmouse *psmouse, bool set_properties)` probes and optionally configures Logitech PS/2++ support.
- No public protocol data structures are exposed; the model table and feature flags are private to `logips2pp.c`.

## Control Flow

The header has no executable flow. It makes the detection symbol available to the psmouse protocol table when Logitech PS/2++ support is compiled.

## Dependencies

Consumers must provide `struct psmouse` and `bool`. The header is scoped to the psmouse driver internals.

## Integration Points

`psmouse-base.c` includes this header for the `PSMOUSE_PS2PP` protocol entry. `logips2pp.c` provides the implementation and installs runtime callbacks during detection.

## Risks

The API returns standard negative error values for no protocol support and zero for enabled support; psmouse probing relies on that convention. Any signature change would break protocol-table integration.

## Test/Build Signals

Compile with `CONFIG_MOUSE_PS2_LOGIPS2PP` and confirm the protocol table links. Runtime validation is represented by successful Logitech model detection and optional PS2++ activation.
