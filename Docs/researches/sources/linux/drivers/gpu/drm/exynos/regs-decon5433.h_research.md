# Research: sources/linux/drivers/gpu/drm/exynos/regs-decon5433.h

## Purpose
`regs-decon5433.h` defines MMIO offsets and bitfields for Exynos5430/Exynos5433 DECON display controller variants, including window registers, timing, interrupts, blending, shadow protection, trigger controls, CRC, QoS, and TV/internal paths.

## Important APIs and Data Structures
- The file is a macro-only register contract, not a C API.
- `DECON_*` macros define register offsets, including parameterized per-window addresses such as `DECON_WINCONx(n)`, `DECON_VIDOSDxA(n)`, and buffer address macros.
- `VIDCON*`, `VIDOUT*`, `WINCONx_*`, `VIDOSD_*`, `VIDINTCON*`, `TRIGCON_*`, `CRCCTRL_*`, and `BLENDERQ_*` macros define control bits and packed field constructors.

## Control Flow
There is no runtime control flow. DECON driver code includes this header and uses the macros to compose register writes for enabling the controller, configuring output interface, programming windows, handling interrupts, and triggering updates.

## Dependencies
The header relies on Linux bit helpers such as `GENMASK` being available through includers. It is hardware-documentation-derived and consumed by Exynos DECON display code outside this work item.

## Integration Points
The macros form the integration boundary between DECON driver logic and Exynos543x display hardware. They align with common Exynos plane state concepts: window enable, blend mode, alpha, source/destination geometry, framebuffer addresses, shadow protection, and frame interrupts.

## Risks
Several register groups differ between Exynos5430 and Exynos5433, so callers must choose the right timing macros and offsets for the active SoC. Packed bitfield macros do minimal range checking and can silently truncate oversized values. Duplicate-looking blend symbols increase the chance of accidental redefinition conflicts if included with other DECON register headers.

## Test and Build Signals
Build signals are compile-time macro usage in DECON drivers. Runtime signals include successful modeset, window update, frame interrupt, trigger behavior, CRC operation, and correct alpha/blending on Exynos543x hardware.
