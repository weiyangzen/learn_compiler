# Research: sources/linux/drivers/gpib/include/gpibP.h

## Purpose
This private gpib_common header aggregates core GPIB types, protocol prototypes, command helpers, Linux GPIB UAPI headers, and internal driver registration/event helper declarations.

## Important APIs/data structures
It declares `gpib_register_driver()`, `gpib_unregister_driver()`, PCI matching helpers, GPIB event queue helpers, pseudo-IRQ helpers, and `gpib_match_device_path()`. It exposes `board_array` and the `registered_drivers` list to internal users. The included headers provide `struct gpib_board`, `struct gpib_interface`, GPIB command byte helpers, and ioctl-facing constants.

## Control flow
This file has no executable flow. It defines the internal linkage points that board drivers call during module init/exit and attach/device matching.

## Dependencies
It depends on `gpib_types.h`, `gpib_proto.h`, `gpib_cmd.h`, `<linux/gpib.h>`, `<linux/gpib_ioctl.h>`, file operations, interrupt, and I/O mapping headers.

## Integration points
Every listed board driver using gpib_common includes this header directly or indirectly. HP 82341, INES, NEC7210 helper code, and LPVO USB all rely on its registration, board, event, and device matching declarations.

## Risks
Because this is a private umbrella header, changing it has a broad compile blast radius. Exposing globals such as `board_array` and `registered_drivers` increases coupling between board drivers and gpib_common internals.

## Test/build signals
Successful compilation of all listed GPIB drivers is the main signal. Runtime signals include drivers registering/unregistering cleanly and internal event queues/pseudo IRQ helpers linking correctly.
