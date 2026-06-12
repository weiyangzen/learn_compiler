# Research: sources/linux/drivers/iio/dac/ad3552r-common.c

## Purpose
Provides shared model data, range/gain calculations, and firmware-property parsers for standard and high-speed AD354x/AD355x DAC drivers.

## Important APIs/Data Structures
- Exports `ad3541r_model_data`, `ad3542r_model_data`, `ad3551r_model_data`, and `ad3552r_model_data` in namespace `IIO_AD3552R`.
- Range tables describe supported millivolt output ranges for AD3542R-family and AD3552R-family parts.
- `ad3552r_calc_custom_gain()`, `ad3552r_calc_gain_and_offset()`, `ad3552r_get_ref_voltage()`, `ad3552r_get_drive_strength()`, `ad3552r_get_custom_gain()`, and `ad3552r_get_output_range()` are exported helper APIs.
- `struct ad3552r_ch_data` stores computed scale/offset and custom gain inputs.

## Control Flow
Callers obtain model data through device match tables, parse reference and drive-strength properties, parse either fixed output range or custom gain configuration from child nodes, write device registers in their own transport layer, then call `ad3552r_calc_gain_and_offset()` to derive IIO scale and offset. Custom ranges are computed from gain scaling, feedback resistor, and gain offset.

## Dependencies
Depends on device properties/fwnode APIs, regulators, bitfield helpers, and common definitions from `ad3552r.h`.

## Integration Points
Used by `ad3552r.c` for SPI register-access devices and `ad3552r-hs.c` for backend streaming devices. Shared exported symbols keep model/range logic consistent across both frontends.

## Risks
`ad3552r_get_drive_strength()` returns an error when the optional property is absent; callers intentionally ignore that specific nonzero path. Reference voltage validation accepts only roughly 2.5 V external input. Custom gain parsing treats several child properties as mandatory when no fixed range is supplied.

## Test/Build Signals
Build signals are namespace exports and imports by AD3552R frontends. Runtime signals include accepted `adi,output-range-microvolt`, valid custom gain child nodes, reference-mode selection, and scale/offset values exposed through IIO.
