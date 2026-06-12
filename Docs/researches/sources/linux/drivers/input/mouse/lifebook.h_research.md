# Research: sources/linux/drivers/input/mouse/lifebook.h

## Purpose

`lifebook.h` declares the psmouse-facing Lifebook touchscreen/touchpad detection, initialization, and module-level DMI setup hooks.

## Important APIs/Data Structures

- `lifebook_detect()` and `lifebook_init()` are the protocol hooks used by psmouse.
- `lifebook_module_init()` performs DMI discovery when `CONFIG_MOUSE_PS2_LIFEBOOK` is enabled.
- A no-op inline `lifebook_module_init()` is provided when the driver is disabled.
- No public state structures are exposed.

## Control Flow

The header only gates symbol availability. The psmouse module can call `lifebook_module_init()` unconditionally; the call either performs DMI setup in `lifebook.c` or compiles to a no-op.

## Dependencies

The declarations require `struct psmouse` and `bool` from psmouse/kernel context. The disabled inline depends on standard kernel compilation context.

## Integration Points

`psmouse-base.c` includes this header for module initialization and protocol table registration. `lifebook.c` provides the implementation and private DMI state.

## Risks

If the config guard is changed incorrectly, psmouse module initialization may lose the DMI setup call or fail to link. Keeping detection/init declarations visible is necessary for the configured protocol table entry.

## Test/Build Signals

Compile psmouse with Lifebook support enabled and disabled. Runtime signal is that DMI-matched systems become eligible for `PSMOUSE_LIFEBOOK` only after `lifebook_module_init()` runs.
