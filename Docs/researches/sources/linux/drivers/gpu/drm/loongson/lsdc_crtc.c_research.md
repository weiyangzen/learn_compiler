# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_crtc.c

## Purpose
Implements Loongson DRM CRTC objects, hardware CRTC operations for LS7A1000 and LS7A2000, mode validation, pixel PLL atomic checking/updating, vblank handling, scanout position, debugfs CRTC diagnostics, manual debug operations, and CRTC initialization.

## Important APIs/Data Structures
Important public APIs are `ls7a1000_crtc_init()` and `ls7a2000_crtc_init()`. Key structures are `struct lsdc_crtc`, `struct lsdc_crtc_state`, and `struct lsdc_crtc_hw_ops`. Static operation tables distinguish LS7A1000 from LS7A2000 vblank counter and DMA-step capabilities.

## Control Flow
CRTC init initializes the per-pipe pixel PLL, assigns variant ops, registers the DRM CRTC with primary and cursor planes, adds helpers, and enables gamma/color management. Atomic check computes PLL parameters for the requested mode. Mode set updates the pixel PLL, optionally selects a DMA step, and writes CRTC timing registers. Atomic enable/disable toggles vblank and output enable. Flush arms or sends pending vblank events.

## Dependencies
Depends on DRM atomic/vblank/debugfs helpers, Loongson register definitions, central driver state, pixel PLL code, and low-level MMIO helpers.

## Integration Points
Called by `lsdc_modeset_init()` through descriptor function pointers. IRQ handlers feed DRM vblank accounting used by CRTC events. Plane code supplies the primary/cursor objects passed into CRTC init.

## Risks
Soft reset and reset paths write hardware registers directly and include delays. Mode validation assumes XRGB8888 pitch for width alignment. Manual debugfs operations can affect live hardware state. LS7A1000 lacks a working hardware vblank counter while LS7A2000 exposes one.

## Test/Build Signals
Build signal is successful registration of both CRTC variants. Runtime signals include valid modes accepted/rejected correctly, PLL debugfs reporting close pixel clocks, vblank events delivered, and scanout position queries working.
