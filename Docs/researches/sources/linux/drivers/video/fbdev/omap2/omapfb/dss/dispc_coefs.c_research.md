# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/dispc_coefs.c

## Purpose
This file provides static DISPC FIR scaling coefficient tables and a lookup function for selecting the appropriate 3-tap or 5-tap table based on the scaling increment. It supports the overlay scaling code in `dispc.c`.

## Important APIs/Data Structures
- Multiple `static const struct dispc_coef` arrays encode 8 FIR phases for 3-tap and 5-tap filters at different scale bands (`M8`, `M9`, `M10`, `M11`, `M12`, `M13`, `M14`, `M16`, `M19`, `M22`, `M26`, `M32`).
- `dispc_ovl_get_scale_coef(int inc, int five_taps)` maps a fixed-point increment to a coefficient table.
- The internal `coefs[]` table pairs inclusive `Mmin`/`Mmax` ranges with 3-tap and 5-tap arrays.

## Control Flow
The lookup divides the incoming increment by 128 to convert it to an `M` scale band, then scans the range table in descending/selected bands. It returns the 5-tap table when `five_taps` is true, otherwise the 3-tap table. For strong upscaling (`M` 0 through 3), it deliberately selects M11, M16, or M19 tables instead of M8 to reduce blockiness and outlines.

## Dependencies
- Includes Linux kernel helpers, OMAP DSS types, and `dispc.h` for `struct dispc_coef`.
- Called by `dispc.c` when writing DISPC FIR coefficient registers.

## Integration Points
- The DISPC overlay setup path calculates horizontal and vertical increments, chooses whether 5-tap filtering is needed, calls this lookup, and writes the returned coefficients into FIR registers.
- The coefficient table shape must match the register packing logic in `dispc_ovl_set_scale_coef()`.

## Risks
- The function returns `NULL` if the increment band is outside all ranges; callers assume valid coefficients, so invalid scaling calculations could lead to null dereference.
- Coefficients are magic hardware tuning data; accidental edits can visibly degrade scaling quality.
- The `inc /= 128` conversion assumes the same fixed-point representation used by DISPC scaling calculations.

## Test and Build Signals
- Build validation checks table type compatibility with `struct dispc_coef`.
- Runtime validation should include scaling ratios across all bands, especially strong upscaling and downscaling, and both 3-tap and 5-tap paths.
- Visual tests should check for artifacts, blockiness, and color/phase errors after overlay scaling.
