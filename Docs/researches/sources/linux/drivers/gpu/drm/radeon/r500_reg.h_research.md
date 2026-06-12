# Research: sources/linux/drivers/gpu/drm/radeon/r500_reg.h

## Purpose

`r500_reg.h` is a private Radeon register map for R300/R400/R500-era display, memory-controller, command-processor, and output blocks. It contains only preprocessor constants: register offsets, bit positions, masks, and field values used by driver code that programs R500-class GPUs and related integrated chipsets.

The file bridges several hardware generations. It starts with R300/R400 graphics-pipeline and cache controls, then defines RS480/RS600/RS690 memory-controller and GART registers, RV515/R520 memory-controller aliases, and a large AVIVO display/output register block covering CRTCs, graphics planes, cursors, LUTs, DACs, TMDS/LVTMA transmitters, LVDS backlight, GPIO/DDC, I2C, and display interrupts.

## Important APIs/Data Structures

There are no C functions or structs. The important exported surface is macro names grouped by hardware block:

- `R300_*` and `R400_*` pipeline macros for polygon modes, multisample positions, tile config, destination pipe config, 2D/3D destination cache flushing, z-cache flushing, and pipe selection.
- `RADEON_CP_STAT`, `RADEON_RBBM_CMDFIFO_*`, and `RADEON_ISYNC_CNTL` for command processor/RBBM synchronization state.
- `RS480_*`, `RS600_*`, and `RS690_*` memory-controller/GART constants for indirect MC access, framebuffer/AGP aperture placement, page-table enablement, TLB/cache invalidation, GART sizing, MSI rearm, and bus-master control.
- `RV515_*` and `R520_*` memory-controller constants, including MC status idle bits, framebuffer and AGP location registers, indirect MC index/data registers, and `R520_MC_CNTL0` channel-width fields.
- `AVIVO_*`, `R500_LVTMA_*`, `R600_LVTMA_*`, and `R700_*_HIGH` display constants for CRTC timing, graphics plane formats, cursor surfaces, LUT programming, line-buffer split, mode interrupt masks, DAC/TMDS/LVTMA/LVDS transmitter control, DDC GPIOs, I2C engine, and display interrupt status.

The header guard is `__R500_REG_H__`.

## Control Flow

The file has no runtime control flow. Its logical flow is by register block:

1. R300/R400 render-pipeline and cache constants.
2. Generic Radeon CP/RBBM/isync constants.
3. RS690 and RS600 memory-controller/GART constants.
4. RV515/R520 memory-controller constants.
5. AVIVO display controller, graphics plane, cursor, LUT, scaler, DAC, TMDS, LVTMA, LVDS, GPIO/DDC, I2C, and display interrupt constants.

Driver code composes values by OR-ing field macros and writing them through MMIO or indirect MC/PLL accessors. For example, the R520 source in this work item uses `R400_GB_PIPE_SELECT`, `R300_DST_PIPE_CONFIG`, `R520_MC_STATUS`, `R520_MC_CNTL0`, and R520 MC channel-width masks from this header.

## Dependencies

The header has no includes and depends only on C preprocessor semantics. Users of the macros must provide the actual register access mechanisms such as `RREG32`, `WREG32`, `RREG32_MC`, `WREG32_MC`, or chipset-specific indirect accessors.

The constants assume the Radeon driver's naming conventions and hardware-family checks are supplied elsewhere. Several definitions distinguish similar hardware blocks by generation, such as R500 versus R600 LVTMA register offsets and R700 reversed high-surface-address register locations.

## Integration Points

This header integrates with R500/Radeon initialization, display, mode-setting, memory-controller, GART, and interrupt code. Within the listed files, `r520.c` includes `r520d.h` directly but also relies on symbols that are defined here through the wider Radeon include graph, including pipe setup and MC status/channel macros.

The AVIVO display definitions are shared vocabulary for code that controls CRTCs, scanout surfaces, cursor surfaces, LUTs, vblank/vline interrupts, DAC power, TMDS/LVTMA output enablement, LVDS power sequencing, backlight, and DDC/I2C access. The RS600/RS690 and RV515/R520 blocks are integration points for chipset-specific memory mapping and GART programming.

## Risks

- Register offsets and bit fields are hardware contracts. A one-bit error can cause blank display, memory corruption, command processor hangs, or broken GART translation.
- Some macros encode generation-specific quirks, such as R700 high-surface-address register reversal and R500/R600 LVTMA offset differences. Callers must select the right macro for the active family.
- The file mixes multiple chip families in one namespace. Similar names such as `RS600_MC_STATUS`, `R520_MC_STATUS`, and `RV515_MC_STATUS` are easy to confuse.
- Several comments indicate uncertain or empirically discovered hardware behavior, especially around transmitter clocks and dithering. Changes need hardware validation, not only build validation.
- There is no type safety: every macro is an integer constant, so invalid combinations are compile-time legal.

## Test/Build Signals

The primary build signal is successful compilation of Radeon DRM code that includes this header. Because this file is macro-only, compile failures usually indicate missing or renamed constants; behavioral regressions require runtime hardware checks.

Useful runtime signals include successful GPU initialization, correct VRAM/GART aperture programming, working display modes on both CRTCs, cursor and page-flip behavior, vblank interrupt delivery, DDC/I2C monitor probing, and stable suspend/resume on R500/AVIVO hardware. For the listed source set, the strongest direct signal is that `r520.c` can program MC and pipe registers and complete `r520_init()`/`r520_resume()` without MC idle timeouts or reset warnings.
