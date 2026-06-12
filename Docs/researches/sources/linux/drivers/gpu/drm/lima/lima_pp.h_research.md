# Research: sources/linux/drivers/gpu/drm/lima/lima_pp.h

## Purpose
This header declares support for Mali pixel processor IP blocks, broadcast PP IRQ handling, and PP scheduler pipe setup.

## Important APIs/Data Structures
It forward-declares `struct lima_ip` and `struct lima_device`. Public functions cover individual PP lifecycle, broadcast PP lifecycle, and PP pipe init/fini.

## Control Flow
The implementation initializes PP hardware, registers IRQ handlers, creates the PP task slab, configures scheduler callbacks, dispatches jobs to one or multiple PP cores, and recovers errors with hard resets.

## Dependencies
It depends on Lima device/IP and scheduler types in C users.

## Integration Points
`lima_device.c` uses this API in IP descriptors and PP pipe setup. `lima_pp.c` integrates with `lima_dlbu` and `lima_bcast` for Mali-450 multi-core rendering.

## Risks
PP frame format differs between Mali-400 and Mali-450. Broadcast/DLBU paths require matching IP presence and correct task frame fields. IRQ completion counts must match the submitted number of PP cores.

## Test/Build Signals
Build validates declarations against `lima_pp.c`. Runtime signals include PP jobs completing on Mali-400 and Mali-450, broadcast IRQ completion, and reset recovery after render errors.
