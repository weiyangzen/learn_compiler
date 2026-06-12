# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_dc_top_regs.h

## Purpose
Defines top-level Verisilicon DC registers for reset, interrupts, and chip identification.

## Important APIs/Data Structures
Macros include `VSDC_TOP_RST`, `VSDC_TOP_IRQ_ACK`, `VSDC_TOP_IRQ_VSYNC(n)`, `VSDC_TOP_IRQ_EN`, `VSDC_TOP_CHIP_MODEL`, `VSDC_TOP_CHIP_REV`, and `VSDC_TOP_CHIP_CUSTOMER_ID`.

## Control Flow
No executable flow. The macros support probe-time identity reading, IRQ handling, and CRTC vblank enable/disable.

## Dependencies
Uses Linux `BIT()` macro. Register offsets are hardware ABI.

## Integration Points
`vs_dc.c` reads identity and IRQ status. `vs_hwdb.c` uses identity register offsets. `vs_crtc.c` toggles `VSDC_TOP_IRQ_EN`. `vs_drm.c` decodes vsync bits for vblank handling.

## Risks
The IRQ ACK register name implies side effects; consumers must match hardware semantics. Vsync bit positions are assumed to equal output ids.

## Test/Build Signals
Compile validates references. Runtime signals are correct chip match, vblank IRQ delivery per output, and no spurious unknown interrupt warnings.
