# Research: sources/linux/drivers/input/mouse/touchkit_ps2.h

## Purpose

This header declares the eGalax TouchKit PS/2 detection entry point for the psmouse subsystem.

## Important APIs/Data Structures

- `touchkit_ps2_detect(struct psmouse *psmouse, bool set_properties)` probes the controller and optionally installs input properties and packet handling.
- The include guard `_TOUCHKIT_PS2_H` prevents duplicate declarations.
- No local data structures are defined; runtime state is stored in the shared `struct psmouse`.

## Control Flow

- This file has no executable control flow.
- It enables psmouse protocol-selection code to call into `touchkit_ps2.c` without depending on that file's private packet macros.

## Dependencies

- Requires prior visibility of `struct psmouse` and `bool` from the including psmouse context.
- Depends on `touchkit_ps2.c` to provide the declared function.

## Integration Points

- Included by `touchkit_ps2.c` and by any psmouse code that registers or probes TouchKit PS/2 support.
- The declared function integrates the TouchKit protocol into psmouse detection and setup.

## Risks

- Prototype drift between this header and `touchkit_ps2.c` would break the psmouse build.
- Because only detection is exported, all protocol behavior must remain reachable through the `psmouse` callbacks installed by the implementation.

## Test/Build Signals

- Build signal: users of `touchkit_ps2_detect()` compile without implicit-function warnings.
- Runtime signal: psmouse can select TouchKit support and install its packet handler through the declared API.
