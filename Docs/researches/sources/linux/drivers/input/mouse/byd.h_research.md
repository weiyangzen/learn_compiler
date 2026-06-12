# Research: sources/linux/drivers/input/mouse/byd.h

## Purpose
`byd.h` is the public interface for the BYD PS/2 touchpad subdriver. It lets the PS/2 mouse core detect and initialize BYD hardware without exposing the implementation details from `byd.c`.

## Important APIs/Data Structures
- `int byd_detect(struct psmouse *psmouse, bool set_properties);` probes for BYD signature data and optionally fills `psmouse` identity fields.
- `int byd_init(struct psmouse *psmouse);` initializes the device, installs protocol callbacks, and configures input capabilities.
- The include guard `_BYD_H` prevents duplicate declarations.

## Control Flow
The header has no runtime control flow. It declares the two functions that form the BYD protocol lifecycle: detect first, initialize after selection.

## Dependencies
The declarations require `struct psmouse` and `bool` to be visible from the including context. The implementation depends on `byd.c`, and the build integration comes from the mouse Makefile appending `byd.o` to `psmouse`.

## Integration Points
The PS/2 mouse core is the primary consumer. `byd.c` is the provider. The header keeps the BYD protocol boundary narrow and mirrors the entry-point style used by other PS/2 subdrivers such as ALPS.

## Risks
Prototype mismatch would break PS/2 protocol registration at build time. Because the header does not include the defining psmouse headers itself, include order matters in consumers.

## Test/Build Signals
The main signal is a successful `CONFIG_MOUSE_PS2_BYD` build with no missing prototype or implicit declaration warnings. Runtime validation is covered through the `byd.c` detect/init path.
