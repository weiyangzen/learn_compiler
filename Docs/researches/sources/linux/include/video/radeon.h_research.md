# Research: sources/linux/include/video/radeon.h

## Purpose
This header is a hardware register and bit-field catalog for ATI/AMD Radeon framebuffer-era devices. It gives driver code stable names for MMIO registers, PLL indexes, memory-controller indexes, CRTC/display registers, cursor/overlay registers, 2D/3D engine controls, interrupt/status bits, bus/AGP/PCI configuration fields, and power/clock controls.

## Important APIs/Data Structures
There are no C structs or callable APIs in this file; the important interface is the macro namespace. `RADEON_REGSIZE` declares a 0x4000 register aperture size. Register-offset macros such as `MM_INDEX`, `MM_DATA`, `CRTC_GEN_CNTL`, `CRTC_H_TOTAL_DISP`, `FP_GEN_CNTL`, `SURFACE*_LOWER_BOUND`, `GEN_INT_CNTL`, `RBBM_STATUS`, `DST_*`, and `DP_*` name MMIO locations. Bit masks and field values with `__MASK` or shifted constants describe how to compose register values, while `pll*` and `ix*` constants name indexed PLL and memory-controller registers.

## Control Flow
The header has no runtime control flow. A Radeon driver includes it, maps the register aperture, then performs read-modify-write sequences against these offsets. Typical flow is to identify device/memory state, program PLLs and display timings, configure frame buffer surface bounds and pitch, enable CRTC/output paths, service interrupt/status registers, and use engine status bits before issuing acceleration commands.

## Dependencies
The file is self-contained and guarded by `_RADEON_H`. It depends only on the including code supplying Linux integer types and MMIO helpers. The numeric constants encode a hardware ABI, so the main dependency is the Radeon register layout rather than other local headers.

## Integration Points
Framebuffer and DRM-era Radeon code can use this header to avoid duplicated magic numbers for display, memory, bus, and engine programming. It integrates with PCI discovery through vendor/device/config register constants and with display setup through CRTC, flat-panel, DAC, GPIO/DDC, cursor, overlay, and PLL definitions.

## Risks
The file mixes many chip generations and alternate register names; using a constant on the wrong ASIC generation can silently program the wrong hardware block. Many fields require precise masking and sequencing, especially clock, memory-controller, surface, and interrupt registers. Because this is pure macro data, compiler checks cannot validate register-width, endian, or generation compatibility.

## Test/Build Signals
A build signal is successful preprocessing/compilation of the Radeon user of this header with no undefined macros. Runtime signals include correct mode setting, stable framebuffer pitch/surface behavior, working DDC/output detection, clean interrupt status handling, and no hangs while polling `RBBM_STATUS` or memory-controller idle bits.
