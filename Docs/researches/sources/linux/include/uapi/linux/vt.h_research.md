# Research: sources/linux/include/uapi/linux/vt.h

## Purpose
Defines the virtual terminal ioctl ABI for console allocation, mode switching, keyboard/display mode coordination, resize, and VT state queries.

## Important APIs/data structures
Exports console limits, `struct vt_mode`, VT ioctl numbers such as `VT_OPENQRY`, `VT_GETMODE`, `VT_SETMODE`, activation/wait ioctls, state structs, resize structs, and mode constants.

## Control flow
User space queries or opens a VT, sets text/graphics/process mode, receives release/acquire signals in process mode, activates or waits for a console, and may resize or query VT state.

## Dependencies
Includes `linux/ioctl.h` and `linux/types.h`.

## Integration points
Used by terminal managers, display servers, login/getty processes, console tools, and kernel VT/console subsystems.

## Risks
Process-mode switching is signal-sensitive and can leave consoles unusable if release/acquire acknowledgments are mishandled. Ioctl numbers are long-standing ABI.

## Test/build signals
Runtime signals include chvt/openvt behavior, graphical server VT switching, resize ioctls, mode get/set, and multi-console state queries.
