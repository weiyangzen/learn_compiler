# Research: sources/linux/include/video/tgafb.h

## Purpose
This header describes the DEC 21030 TGA framebuffer hardware layout, register fields, RAMDAC constants, PLL limits, and private driver state.

## Important APIs/Data Structures
Macros identify TGA variants (`TGA_TYPE_8PLANE`, `TGA_TYPE_24PLANE`, `TGA_TYPE_24PLUSZ`), memory-space offsets for ROM, registers, and framebuffer apertures, TGA drawing/timing/cursor registers, horizontal/vertical timing field masks, valid-output bits, mode/raster operation values, PLL base/max frequencies, and BT485/BT463/BT459 RAMDAC registers. `struct tga_par` stores the device pointer, mapped memory/register/framebuffer bases, type/revision, blank state, mode geometry, timing register values, PLL frequency, bpp, sync-on-green flag, and pseudo-palette.

## Control Flow
Probe maps the TGA memory space, determines variant and chip revision, selects framebuffer aperture, computes timing/PLL values, and fills `tga_par`. Mode-setting writes horizontal/vertical timing, PLL/RAMDAC, base address, deep/mode registers, and valid-output bits. Palette and cursor paths use RAMDAC constants appropriate to the board type.

## Dependencies
The header references `struct device`, `void __iomem`, and kernel integer types from including code. It is tied to DEC TGA hardware and RAMDAC variants rather than external helper APIs.

## Integration Points
It integrates with PCI or TurboChannel device discovery, fbdev mode-setting, RAMDAC palette/cursor handling, and blanking state management.

## Risks
Variant-specific framebuffer offsets and RAMDAC register sets differ; using the 8-plane path on a 24-plane board, or vice versa, will program the wrong aperture. Timing masks require proper bit packing. PLL frequency units and comments must be interpreted consistently by the driver.

## Test/Build Signals
Build signals include successful compilation of the TGA framebuffer driver. Runtime signals include correct device type detection, visible scanout at expected resolution/depth, functional palette/cursor updates, and stable blank/unblank transitions.
