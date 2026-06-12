# Research: sources/linux/drivers/gpu/drm/armada/armada_hw.h

## Purpose
`armada_hw.h` is the Armada LCD/SPU hardware register map and bitfield catalog used by the Armada DRM CRTC, primary plane, and overlay paths.

## Important APIs/Data Structures
- Register offsets include DMA/video-plane addresses, graphics-plane addresses, porch/active timing registers, SRAM controls, IRQ registers, and Armada-510-specific advanced registers.
- Format and modifier constants include `CFG_565`, `CFG_8888`, `CFG_420`, `CFG_SWAPRB`, `CFG_SWAPUV`, `CFG_YUV2RGB`, `CFG_GRA_FMT()`, and `CFG_DMA_FMT()`.
- Control bits cover plane enables, framebuffer toggling for interlace, palette/gamma/CBSH enable, color-key mode, scaling, alpha, SRAM power-down, IOPAD modes, IRQ status, and CSC configuration.

## Control Flow
This header has no runtime control flow. It supplies constants that other files compose into queued MMIO writes.

## Dependencies
It depends on kernel bit helpers such as `BIT()` and `GENMASK()` being available through including C files.

## Integration Points
`armada_plane.c` and `armada_overlay.c` use these definitions to program scanout dimensions, source addresses, pitches, format conversion, color controls, SRAM power, and plane enable state.

## Risks
Register definitions are shared by interrupt-time and atomic-commit paths, so incorrect masks can corrupt unrelated fields. Some fields are variant-specific, especially Armada 510 advanced and clock bits.

## Test/Build Signals
Build coverage should include Armada DRM with primary and overlay planes. Runtime signals are successful mode setting, overlay enable/disable, interlaced modes, color-key behavior, and absence of register-update warnings.
