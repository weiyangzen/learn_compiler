# Research: sources/linux/drivers/media/i2c/ccs/ccs-limits.h

## Purpose

`ccs-limits.h` declares the logical limit namespace used by the CCS driver. It defines `struct ccs_limit`, the generated `CCS_L_*` numeric IDs, offset helpers for indexed limits, and the `CCS_L_LAST` sentinel that bounds the limit table.

## Important APIs/Data Structures

- `struct ccs_limit` describes a hardware-backed limit with `reg`, `size`, `flags`, and `name`.
- `CCS_L_FL_SAME_REG` marks generated table entries that share logical offset handling.
- `extern const struct ccs_limit ccs_limits[]` is provided by `ccs-limits.c`.
- `CCS_L_*` macros assign stable numeric IDs for frame format, gain, timing, PLL, geometry, scaling, compression, test modes, PHY, binning, corrections, flash, PDAF, and bracketing capabilities.
- `CCS_L_*_OFFSET(n)` helpers define byte offsets within variable-length logical limits.
- `CCS_L_LAST` is the expected logical-limit count used for bounds checks.

## Control Flow

This header has no executable flow. Its numeric IDs drive runtime limit access through `CCS_LIM()` and `CCS_LIM_AT()` in `ccs.h`, which call `ccs_get_limit()` in `ccs-core.c`.

## Dependencies

- Includes Linux `bits.h` and `types.h`.
- Generated in lockstep with `ccs-limits.c` and `ccs-regs.h`.
- Consumed heavily by `ccs-core.c`, `ccs-quirk.c`, and `ccs-reg-access.c`.

## Integration Points

- `ccs-core.c` uses `CCS_L_LAST` to size `ccs_limit_offsets[]` and validate table iteration.
- All sensor capability checks in stream setup, controls, PLL setup, format discovery, scaling, cropping, NVM, PHY setup, and sysfs paths use these IDs.
- Quirk functions patch selected logical limits by ID.
- Register conversion in `ccs-reg-access.c` consults `CCS_L_CLOCK_CAPA_TYPE_CAPABILITY` through `CCS_LIM()`.

## Risks

- Numeric ID order is ABI-like inside the driver: changing it without regenerating `ccs-limits.c` breaks all limit lookups.
- Offset helper formulas must match the byte spans in `ccs_limits[]`.
- The large flat namespace makes copy/paste mistakes easy when adding new limits.
- Generated headers should not be manually edited because register, limit, and data-table metadata must stay synchronized.

## Test/Build Signals

- Build signal is successful compilation of all CCS sources using these macros.
- Runtime validation signal is clean `ccs_module_init()` offset construction and successful sensor capability reads.
- Functional signals include correct PLL range calculation, format enumeration, binning/scaling support, and control range setup derived from `CCS_LIM()` values.
