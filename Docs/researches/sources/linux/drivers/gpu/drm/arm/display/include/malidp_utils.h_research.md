# Research: sources/linux/drivers/gpu/drm/arm/display/include/malidp_utils.h

## Purpose
This header provides small utility helpers shared by Mali display and Komeda code: bitmask predicates, a polling sleep macro, and inclusive range checks.

## Important APIs/data structures
Important definitions are `has_bit()`, `has_bits()`, `dp_wait_cond()`, `struct malidp_range`, `set_range()`, and `malidp_in_range()`.

## Control flow
`dp_wait_cond()` loops until a condition becomes true or a retry count expires, sleeping with `usleep_range()` between attempts and returning `0` or `-ETIMEDOUT`. Range helpers initialize and test `[start, end]` limits.

## Dependencies
The header depends on `<linux/delay.h>` and `<linux/errno.h>`, plus kernel `BIT()` support from included kernel headers in callers.

## Integration points
D71 mode changes, reset, and IOMMU connect/disconnect use `dp_wait_cond()`. Komeda pipeline and component validation uses `malidp_range` for layer/scaler/compositor/splitter/merger size limits.

## Risks
The condition argument in `dp_wait_cond()` can be evaluated multiple times, so callers must avoid side effects except intended register reads. Range checks are inclusive, which must match hardware limits.

## Test/build signals
Compile coverage comes from inline users. Runtime signals include bounded waits during reset/opmode/IOMMU transitions and correct atomic rejection of out-of-range plane or writeback sizes.
