# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_regs.h

## Purpose
Defines Loongson display-controller register offsets, PLL register locations, bit masks, pixel formats, DMA steps, cursor formats/sizes, interrupt bits, GPIO DDC registers, HDMI registers, AVI infoframe controls, and vblank counter registers.

## Important APIs/Data Structures
Important groups include LS7A1000/LS7A2000 config register bases, pixel/GFX PLL offsets, `LSDC_CRTCx_*` registers, `CFG_*` CRTC bits, sync fields, `LSDC_INT_REG` bits and enables, GPIO I2C registers, HDMI interface/PHY/PLL/AVI registers, and `LSDC_CRTCx_VSYNC_COUNTER_REG`.

## Control Flow
No executable control flow. The macros encode how all other Loongson units address and program hardware.

## Dependencies
Depends on Linux bitops and types for `BIT()` and `GENMASK()`.

## Integration Points
Consumed by CRTC, plane, output, IRQ, I2C, PLL, descriptors, and central register helper code. It is the hardware contract for all register-level operations in the listed driver files.

## Risks
Several comments document hardware irregularities such as mixed pipe interrupt bits, non-uniform register offsets, and differing interrupt clear semantics. Any offset or bit mask error can break modeset, cursor, IRQ, DDC, or HDMI output. Some comments contain typos but the constants are what code uses.

## Test/Build Signals
Build signal is compile-time macro use across Loongson objects. Runtime signals include correct modeset, vblank, DDC, cursor, PLL, and HDMI behavior.
