# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_irq.c

## Purpose
Implements interrupt handlers for LS7A1000 and LS7A2000 display controllers, with variant-specific interrupt status clearing and DRM vblank dispatch.

## Important APIs/Data Structures
Exports `ls7a2000_dc_irq_handler()` and `ls7a1000_dc_irq_handler()`. Both read `LSDC_INT_REG`, store status in `ldev->irq_status`, clear status with variant-specific semantics, and call `drm_handle_vblank()` for CRTC0/CRTC1 VSYNC bits.

## Control Flow
On IRQ, the handler checks whether any low 16 status bits are set. If none, it warns and returns `IRQ_NONE`. LS7A2000 clears by writing one bits back. LS7A1000 clears VSYNC status by writing zero to those bits. Vblank events are dispatched after status capture and clear.

## Dependencies
Depends on DRM print/vblank APIs, central driver state, and interrupt/register constants from `lsdc_regs.h`.

## Integration Points
Function pointers are selected by chip descriptors in `loongson_device.c` and registered in `lsdc_pci_probe()` when hardware vblank is enabled.

## Risks
Clearing semantics differ by hardware and are easy to regress. The handlers warn on shared IRQs with no matching status, which may be noisy if sharing is common. Only VSYNC bits are converted into DRM events; other status bits are stored but not handled here.

## Test/Build Signals
Build signal is descriptor function pointers resolving. Runtime signals include successful IRQ registration and vblank counters/events advancing on both CRTCs.
