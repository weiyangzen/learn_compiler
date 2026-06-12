# Research: sources/linux/drivers/iio/industrialio-gts-helper.c

## Purpose
- Provides gain-time-scale conversion helpers for IIO light sensors.
- Builds available scale and integration-time tables from supported hardware gain selectors and integration-time selectors, and helps drivers preserve scale when changing gain or time.

## Important APIs/data structures
- Operates on `struct iio_gts`, `struct iio_gain_sel_pair`, and `struct iio_itime_sel_mul` from `<linux/iio/iio-gts-helper.h>`.
- Exported initialization and table APIs include `devm_iio_init_iio_gts()`, `iio_gts_all_avail_scales()`, `iio_gts_avail_scales_for_time()`, and `iio_gts_avail_times()`.
- Exported lookup/conversion APIs include `iio_gts_total_gain_to_scale()`, selector/gain lookup helpers, minimum/closest gain helpers, scale-to-gain/time searches, total gain calculation, scale calculation, and helpers for choosing new gain when integration time changes.
- Internal helpers linearize/delinearize scales, allocate per-time scale arrays, sort gains/scales, merge duplicate combined scale values, and purge devm-managed tables.

## Control flow
- `devm_iio_init_iio_gts()` calls the internal initializer, which stores max scale, gain/time tables, table sizes, scaler units, and then sanity-checks all entries.
- If available tables are requested, the helper builds per-time scale tables, computes per-time gains, sorts scale/gain pairs, merges duplicate combined scales, builds integration-time values in integer-plus-micro form, and registers devm cleanup.
- Scale conversion starts by linearizing max scale and requested scale into a common integer unit, calculating total gain as `max / scale`, and decomposing that total gain into gain and time portions when needed.
- Gain/time selector lookup functions scan the supplied tables and return selectors or gains, with `-EINVAL` for missing exact matches.
- New-gain helpers compare old and new integration-time multipliers and choose a gain selector or gain that best preserves scale while honoring available hardware gain values and optional minimum-gain constraints.
- Cleanup purges allocated scale and time tables when devm cleanup runs or when initialization fails.

## Dependencies
- Depends on kernel integer math, 64-bit division, overflow helpers, sorting, min/max helpers, allocation, devm actions, units constants, and IIO value type definitions.
- Does not touch IIO device registration directly; it is a library for sensor drivers that expose gain, integration time, and scale ABI values.

## Integration points
- Light sensor drivers use it to implement `read_avail`, `read_raw`, and `write_raw` style scale/gain/time controls with consistent IIO value formatting.
- Returned available scale/time arrays are intended for IIO `IIO_AVAIL_LIST` values, with types such as `IIO_VAL_INT_PLUS_NANO` or integer-plus-micro style integration times.
- The exported namespace is `IIO_GTS_HELPER`, so users must import that namespace when built as modules.

## Risks
- The math requires exact divisibility in several paths; unsupported fractional relationships return `-EINVAL` instead of approximating.
- Scale linearization uses fixed units and 64-bit arithmetic; invalid max scale, zero scale, or overflow-prone inputs must be rejected by sanity checks and conversion paths.
- Duplicate total-gain combinations are merged for available scale lists, so drivers must not assume one-to-one mapping between listed scale and a specific gain/time pair.
- Selection helpers that preserve scale may choose the closest lower gain or enforce minimum gain; driver policy must match the expected sensor behavior.
- Table lifetimes are tied to the device-managed cleanup; drivers should not retain pointers after device teardown.

## Test/build signals
- Build signals include namespace exports under `IIO_GTS_HELPER` and successful compilation against the helper header structures.
- Unit-style tests should cover linearize/delinearize behavior, scale table sorting and duplicate removal, invalid table entries, exact selector lookup, closest-lower gain behavior, and scale preservation across integration-time changes.
- Driver integration tests should validate `*_available` sysfs output ordering, scale writes that map to supported gain/time pairs, and error returns for unsupported scales.
