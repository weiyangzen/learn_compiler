# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_pixpll.h

## Purpose
Declares Loongson pixel PLL parameters, operations, object state, and initialization API.

## Important APIs/Data Structures
Defines `struct lsdc_pixpll_parms`, `struct lsdc_pixpll_funcs`, and `struct lsdc_pixpll`. Exposes `lsdc_pixpll_init()`.

## Control Flow
No executable control flow is present.

## Dependencies
Depends on DRM device declarations and standard integer types.

## Integration Points
Embedded in each `struct lsdc_crtc` and used by CRTC atomic check/mode set and debugfs clock reporting.

## Risks
The operation callbacks are mandatory for CRTC code; an incompletely initialized PLL object would cause null function calls.

## Test/Build Signals
Compile-time signal is CRTC state embedding and function calls resolving. Runtime signal is per-pipe PLL objects initialized during CRTC creation.
