# Research: sources/linux/drivers/video/fbdev/acornfb.h

## Purpose
This header defines the private Acorn VIDC framebuffer data structures, palette layouts, timing records, and VIDC20 register bit definitions consumed by `acornfb.c`. It encapsulates hardware-facing constants for Acorn platforms with VIDC20 support.

## Important APIs/Data Structures
`struct acornfb_par` carries device state, framebuffer end address, DRAM/VRAM sizing, monitor type, DPMS flag, palette cache, and a 16-entry pseudo-palette. `union palette` overlays VIDC20 and earlier VIDC palette formats over a raw integer word. `struct vidc_timing` stores horizontal/vertical generator fields plus VIDC20 PLL/control data. `struct modex_params` and `struct modey_params` describe mode timing search parameters used by platform-specific helpers.

## Control Flow
The header itself has no runtime flow, but `#ifdef HAS_VIDC20` gates VIDC20-specific includes, register constants, and data width controls. `acornfb.c` fills `struct acornfb_par`, computes `struct vidc_timing`, writes palette words through `union palette`, and programs the VIDC20 registers using the masks defined here.

## Dependencies
With `HAS_VIDC20`, the header includes `<asm/hardware/iomd.h>` and expects platform-provided functions or macros such as VIDC writes and Acorn default control calculations. It also assumes Linux integer typedefs such as `u_int` and `u32` are available through including C files. `VIDC_PALETTE_SIZE` and `VIDC_NAME` are defined only in the VIDC20 branch in this file.

## Integration Points
`acornfb.c` relies on `struct acornfb_par` as its `fb_info.par`-style state object, on `VIDC_PALETTE_SIZE` for palette bounds, and on `VIDC20_CTRL`, `VIDC20_ECTL`, and `VIDC20_DCTL` bitfields while programming mode timings. The palette layout directly affects `fb_setcolreg` behavior for pseudocolor and directcolor modes.

## Risks
Bitfield layout in hardware palette structures is compiler- and endianness-sensitive unless the supported Acorn ABI is fixed. Many constants are only present under `HAS_VIDC20`, so the C file must maintain matching compile-time guards. Register bit definitions are low-level hardware contracts; incorrect masks can silently produce unusable video timing or color output.

## Test/Build Signals
The primary signal is successful compilation of `acornfb.c` for an Acorn/VIDC20 platform. Runtime signals include correct mode programming, palette updates, and DMA display output. Header regressions usually appear as missing symbol errors, wrong palette colors, or invalid VIDC20 control register values.
