# Research: sources/linux/drivers/hwmon/ntc_thermistor.c

## Purpose
This platform driver exposes supported NTC thermistors as hwmon temperature sensors. It reads an ADC voltage through IIO, converts the divider voltage to thermistor resistance based on board properties, and interpolates a compensation table into millidegrees Celsius.

## Important APIs/data structures
- `enum ntc_thermistor_type`, `struct ntc_compensation`, `struct ntc_type`, and `ntc_type[]` identify supported Murata, EPCOS, and Samsung thermistor tables.
- `struct ntc_data` stores compensation data, pull-up voltage/resistance, pull-down resistance, divider orientation, and the IIO channel.
- `ntc_adc_iio_read()` reads processed IIO voltage, with raw/processed fallback and a final 12-bit ADC assumption.
- `get_ohm_of_thermistor()` calculates thermistor resistance for positive or ground-connected divider topologies.
- `lookup_comp()` and `get_temp_mc()` find table bounds and interpolate resistance to millidegrees C.
- `ntc_chip_info` exposes `temp_input`, `temp_type`, and chip thermal-zone registration capability.

## Control flow
Probe allocates state, parses the IIO voltage channel and `pullup-uv`, `pullup-ohm`, `pulldown-ohm`, and `connected-positive` properties, selects the compensation table from match data, and registers hwmon. Each temperature read obtains ADC microvolts, converts to ohms, rejects out-of-range values, then interpolates the table.

## Dependencies
The file depends on platform devices, OF/property matching, IIO consumer APIs, hwmon, fixed-point interpolation, 64-bit division helpers, and the provided thermistor compensation tables. It requires the ADC channel to report `IIO_VOLTAGE`.

## Integration points
It binds through platform ids and OF compatibles such as `murata,ncp15wb473` and `epcos,b57330v2103`. Board description supplies the analog divider parameters, while hwmon consumers read standard temperature attributes and thermal-zone registration can consume the chip channel.

## Risks
Voltage-to-resistance equations are sensitive to zero pull-up/pull-down values and divider orientation; invalid combinations are rejected at probe, but bad board data can still produce wrong temperatures. The fallback path assumes a 12-bit ADC referenced to `pullup_uv` if IIO conversion fails. Compensation tables are expected to be monotonic in resistance, and interpolation assumes the measured resistance is inside the table range.

## Test/build signals
Build coverage requires IIO consumer, hwmon, and platform/OF support. Runtime signals include probe rejection for missing properties or non-voltage IIO channels, stable `temp1_input` values over known resistor test points, `temp1_type` reporting thermistor type `4`, and correct handling of ADC values at 0 or above pull-up voltage as `-ENODATA`.
