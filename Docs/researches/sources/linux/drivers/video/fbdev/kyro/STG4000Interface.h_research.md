# Research: sources/linux/drivers/video/fbdev/kyro/STG4000Interface.h

## Purpose

This header defines the internal interface between the Kyro fbdev front end and the STG4000 hardware programming helpers for RAMDAC setup, timing generation, core PLL setup, and overlay control.

## Important APIs/Data Structures

- RAMDAC functions: `InitialiseRamdac`, `DisableRamdacOutput`, and `EnableRamdacOutput`.
- Timing generator functions: `DisableVGA`, `StopVTG`, `StartVTG`, and `SetupVTG`.
- Clock/device functions: `ProgramClock` and `SetCoreClockPLL`.
- Overlay functions: `ResetOverlayRegisters`, `CreateOverlaySurface`, `SetOverlayBlendMode`, `SetOverlayViewPort`, and `EnableOverlayPlane`.
- It includes `video/kyro.h`, which supplies public Kyro timing and ioctl-related structures used by the prototypes.

## Control Flow

This header has no executable flow. Its compile-time role is to provide a stable declaration set so `fbdev.c` can orchestrate hardware mode changes without directly owning the register-level details implemented in separate source files.

## Dependencies

The prototypes depend on `struct pci_dev`, `STG4000REG`, `struct kyrofb_info`, and `OVRL_BLEND_MODE`. `STG4000REG` and the overlay enum are defined by `STG4000Reg.h`, which users of this header include in the Kyro source files before or alongside it.

## Integration Points

`fbdev.c` includes this header to call all helper layers. `STG4000InitDevice.c`, `STG4000Ramdac.c`, `STG4000VTG.c`, and `STG4000OverlayDevice.c` provide the declared definitions and share the same function contracts.

## Risks

The header exposes raw `volatile STG4000REG __iomem *` pointers, so callers and callees must agree on MMIO mapping lifetime and register layout. There is no abstraction for multiple cards beyond passing the register pointer; `fbdev.c` also keeps global device state, so multi-device safety depends on the front end.

## Test/Build Signals

Build signals include no missing prototypes or incompatible declarations across all Kyro objects. Link success confirms every declared function used by `fbdev.c` has one definition in the object list. Runtime signals are indirect through successful mode setting and overlay ioctls.
