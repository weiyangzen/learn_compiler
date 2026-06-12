# Research: sources/linux/include/linux/iio/iio-gts-helper.h

## Purpose
Defines the IIO gain-time-scale helper used by light and similar sensors whose scale depends on a gain selection and integration time.

## Important APIs/Data Structures
`struct iio_gain_sel_pair`, `struct iio_itime_sel_mul`, and `struct iio_gts` describe supported gains, integration times, scale tables, and available-value caches. Helpers validate/find selections, convert total gain to scale, find closest gain/time for a requested scale, and expose available times/scales.

Structures: `struct device`, `struct iio_gain_sel_pair`, `struct iio_itime_sel_mul`, `struct iio_gts`.
Representative macros/constants: `__IIO_GTS_HELPER__`, `GAIN_SCALE_GAIN`, `GAIN_SCALE_ITIME_US`.
Representative prototypes/inlines: `itime = iio_gts_find_itime_by_sel(gts, sel);`; `itime = iio_gts_find_itime_by_time(gts, time);`; `return iio_gts_find_itime_by_time(gts, time_us) != NULL;`; `int iio_gts_find_sel_by_gain(struct iio_gts *gts, int gain);`; `return iio_gts_find_sel_by_gain(gts, gain) >= 0;`; `int iio_find_closest_gain_low(struct iio_gts *gts, int gain, bool *in_range);`; `int iio_gts_find_gain_by_sel(struct iio_gts *gts, int sel);`; `int iio_gts_get_min_gain(struct iio_gts *gts);`; `int iio_gts_find_int_time_by_sel(struct iio_gts *gts, int sel);`; `int iio_gts_find_sel_by_int_time(struct iio_gts *gts, int time);`.

## Control Flow
A driver initializes `struct iio_gts` with max scale and supported tables; read/write paths translate requested IIO scale or integration time into hardware selectors; available callbacks return precomputed value lists.

## Dependencies
- Direct includes: `linux/types.h`.

## Integration Points
Used by IIO sensor drivers to implement `read_avail`, scale, and integration-time attributes consistently with `IIO_VAL_*` value conventions.

## Risks
The helper assumes coherent gain/time tables. Mismatched multipliers, unsorted expectations, or stale availability arrays can make scale selection inaccurate even when API calls succeed.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
