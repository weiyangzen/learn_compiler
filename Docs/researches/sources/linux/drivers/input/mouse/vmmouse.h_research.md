# Research: sources/linux/drivers/input/mouse/vmmouse.h

## Purpose

This header declares the VMware/QEMU virtual mouse psmouse entry points and defines the PS/2 device-name prefix used by the vmmouse implementation.

## Important APIs/Data Structures

- `VMMOUSE_PSNAME` is the string prefix used when naming the virtual PS/2 mouse input device.
- `vmmouse_detect(struct psmouse *psmouse, bool set_properties)` probes hypervisor support and optionally sets psmouse identity fields.
- `vmmouse_init(struct psmouse *psmouse)` enables the hypervisor absolute-pointer channel and installs protocol callbacks.
- No runtime structure is exposed; `struct vmmouse_data` remains private to `vmmouse.c`.

## Control Flow

- This header has no executable control flow.
- It lets psmouse protocol-selection code call detection first and initialization only after the protocol is selected.

## Dependencies

- Requires visibility of `struct psmouse` and `bool` in including code.
- Depends on `vmmouse.c` for the declared function implementations.

## Integration Points

- Included by `vmmouse.c` and any psmouse code that references the virtual mouse protocol.
- The constants and prototypes are the narrow public contract between vmmouse and the rest of the psmouse subsystem.

## Risks

- Prototype mismatch would break protocol registration at build time.
- Since only detect/init are exposed, all lifecycle hooks must be installed correctly by `vmmouse_init()`.

## Test/Build Signals

- Build signal: psmouse code compiles against `vmmouse_detect()` and `vmmouse_init()`.
- Runtime signal: selected vmmouse protocol names devices with the expected `VirtualPS/2` prefix.
