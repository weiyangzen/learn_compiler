# Research: sources/linux/drivers/iio/health/afe440x.h

## Purpose
This header defines shared register constants, bit masks, IIO channel macros, and sysfs helper types for TI AFE440x optical heart-rate and pulse-oximeter AFE drivers.

## Important APIs/Data Structures
- Register definitions cover common timing, control, LED, ADC-result, and power-cycle registers.
- Bit definitions describe reset, timer enable, separate-gain enable, power-down, dynamic-control, and clock-divider fields.
- `AFE440X_INTENSITY_CHAN()` and `AFE440X_CURRENT_CHAN()` generate common IIO channel descriptors.
- `struct afe440x_val_table`, `struct afe440x_attr`, `AFE440X_TABLE_ATTR()`, and `AFE440X_ATTR()` implement table-backed custom sysfs attributes.

## Control Flow
The header has no runtime flow by itself. It shapes driver control flow by standardizing how AFE440x drivers expose ADC channels, LED-current outputs, available table values, and field-backed read/write sysfs attributes.

## Dependencies
Consumers must include IIO core/sysfs types, Linux bit helpers, device attributes, and container macros before or alongside this header. The macros assume driver-local `afe440x_show_register()` and `afe440x_store_register()` functions.

## Integration Points
Included by AFE440x-family source files such as `afe4404.c`. Generated attributes plug into an IIO driver's attribute group, while channel macros plug into its `iio_chan_spec` array.

## Risks
The attribute macros depend on exact local function names, so reuse requires matching driver glue. The channel macros set scan indices and addresses equal to the passed logical index, which requires matching lookup tables in the including driver.

## Test/Build Signals
Compile-time failures are the primary signal: missing IIO types, missing show/store callbacks, or inconsistent enum/table sizes surface when the including driver builds.
