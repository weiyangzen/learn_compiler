# Research: sources/linux/drivers/usb/typec/bus.h

## Purpose
`bus.h` defines the internal alternate-mode wrapper used by the Type-C class and altmode bus implementation. It is not a public UAPI header; it connects class-created altmode devices with bus-time mux, retimer, partner, and cable-plug state.

## Important APIs/Data Structures
- `struct altmode` embeds `struct typec_altmode adev`.
- It tracks an integer ID, Type-C mux and retimer handles, supported data roles, sysfs attribute groups, partner altmode pointer, and up to two cable plug altmode pointers.
- `to_altmode()` converts a `struct typec_altmode *` to the containing `struct altmode`.
- Declares `struct typec_mux` and `struct typec_retimer` without exposing their definitions.

## Control Flow
- The header itself has no executable flow.
- `class.c` allocates and initializes `struct altmode`; `bus.c` consumes partner and plug links to route altmode callbacks and configure mux/retimer state.

## Dependencies
- Includes `<linux/usb/typec_altmode.h>` for the public altmode object and operation types.
- Depends on internal agreement with `class.c` and `bus.c` about ownership of `partner`, `plug[]`, and `attrs`.

## Integration Points
- Shared by Type-C class registration paths and the Type-C altmode bus dispatch paths.
- The embedded `adev.dev` is the actual device seen by driver core and sysfs.

## Risks
- Incorrect partner or plug pointer lifetime can cause bus callbacks to dereference stale objects.
- The fixed `attrs[5]` and `plug[2]` dimensions assume current Type-C sysfs and SOP plug model.
- Because this is internal, out-of-tree users depending on it are vulnerable to layout changes.

## Test/Build Signals
- Header correctness is validated indirectly by compiling `class.c` and `bus.c`.
- Runtime validation appears through altmode registration, sysfs attributes, partner links, and successful mux/retimer state changes.
