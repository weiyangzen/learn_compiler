# Research: sources/linux/drivers/vdpa/pds/cmds.h

## Purpose
This header declares the PDS vDPA admin queue command wrapper API used by the device implementation.

## Important APIs/Data Structures
It declares hardware initialization, device reset/status, MAC update, maximum queue-pair update, VQ initialization, and VQ reset helpers. The signatures use `struct pds_vdpa_device` and `struct pds_vdpa_vq_info`, plus queue identifiers and packed-ring invert-index values.

## Control Flow
The header has no runtime control flow. It lets `vdpa_dev.c` call the command implementations in `cmds.c` at specific vDPA state transitions: device add, reset, FEATURES_OK/DRIVER_OK changes, queue ready changes, and queue teardown.

## Dependencies
The declarations depend on PDS vDPA private structures from `vdpa_dev.h` and kernel integer types. Including files are responsible for having those types visible before or alongside this header.

## Integration Points
This header forms the boundary between the vDPA policy layer and the PDS adminq transport layer. `vdpa_dev.c` should not need to know the exact admin queue union layout because these functions encapsulate it.

## Risks
Any signature change must be synchronized with both `cmds.c` and all call sites in `vdpa_dev.c`. Queue state conversion details, especially packed-ring invert index handling, are part of the API and must remain consistent between caller and callee.

## Test/Build Signals
Compile-time linkage verifies that all declared functions are implemented and referenced consistently. Runtime command behavior is visible through debug logging in `cmds.c` and device-add/reset outcomes in `vdpa_dev.c`.
