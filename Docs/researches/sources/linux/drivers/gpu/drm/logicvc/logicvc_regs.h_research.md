# Research: sources/linux/drivers/gpu/drm/logicvc/logicvc_regs.h

## Purpose
Defines LogiCVC MMIO register offsets and bit fields for timing, control, interrupts, power, IP version, background color, buffer selection, and per-layer registers.

## Important APIs/Data Structures
Important constants include timing registers, `LOGICVC_CTRL_*` signal bits, `LOGICVC_INT_STAT_V_SYNC`, `LOGICVC_INT_MASK_V_SYNC`, power-control bits, IP version masks, `LOGICVC_LAYER_*_REG(i)` accessors, and layer control flags.

## Control Flow
No executable control flow. Register accessor macros encode how CRTC, layer, interface, and IRQ code address hardware.

## Dependencies
Depends on bit macros such as `BIT()` and `GENMASK()` being available from includers.

## Integration Points
Used by every LogicVC implementation unit that touches registers: CRTC timing and vblank, DRM IRQ handler, interface video enable, layer setup, and capability matching.

## Risks
Incorrect offsets or bit masks can misprogram display timing, fail to clear interrupts, corrupt layer registers, or misdetect IP version. Layer register stride assumptions must match hardware.

## Test/Build Signals
Build signal is compile-time use across LogicVC objects. Runtime signals include correct register reads/writes observed through working modeset, vblank, and layer updates.
