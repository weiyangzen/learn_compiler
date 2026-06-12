# Research: sources/linux/drivers/gpu/drm/tve200/tve200_drm.h

## Purpose
Provides TVE200 shared declarations, register offsets, bit definitions, driver metadata, and the private device structure used by the driver and display implementation.

## Important APIs and Data Structures
Defines driver identity constants, TVE200 register offsets, control/status bits, interrupt bits, and format-related control fields. `struct tve200_drm_dev_private` holds the DRM device pointer, simple display pipe, connector, bridge, clock, MMIO base, and IRQ. Function prototypes expose display, connector, encoder, and dumb-buffer helpers.

## Control Flow
The header itself has no runtime flow, but it defines the register contract used by probe, IRQ, pipe enable/disable, and mode validation paths.

## Dependencies
Includes Linux IRQ return types and DRM simple KMS helper declarations. Forward declarations avoid pulling complete DRM types into every user.

## Integration Points
Included by `tve200_drv.c` and `tve200_display.c`. Its structure fields connect platform resources discovered during probe with display pipe callbacks.

## Risks
Incorrect bit definitions directly affect hardware programming. Private structure changes require coordinated updates in both C files. Some declared prototypes are not implemented in this subset, so their availability depends on build composition outside this file's own declarations.

## Test and Build Signals
Build signals are absence of undefined register or structure references in TVE200 objects. Runtime signals include correct register programming under display enable and IRQ handling.
