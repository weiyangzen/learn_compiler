# Research: sources/linux/drivers/iio/chemical/sgp40.c

## Purpose
This I2C IIO driver supports the Sensirion SGP40 VOC sensor. It exposes raw resistance, a calculated VOC index, writable temperature and humidity compensation outputs, and a writable resistance calibration bias.

## Important APIs/Data Structures
`struct sgp40_data` holds the device/client, compensation humidity and temperature, resistance calibration bias, and a mutex. `struct sgp40_tg_measure` and `struct sgp40_tg_result` define the CRC-protected command/result frames. `sgp40_measure_resistance_raw()` performs the compensated measurement, and `sgp40_calc_voc()` estimates VOC index using integer fixed-point exponential approximation.

## Control Flow
Probe initializes the CRC table and defaults to 50 percent relative humidity, 25 C, and bias 30000, then registers four IIO channels. Raw resistance and processed VOC reads perform an I2C measurement and CRC check. Temperature/humidity output writes update the compensation state, while calibration-bias writes adjust the VOC transfer function.

## Dependencies
The file depends on I2C, CRC8, mutexes, delays, and IIO core. It has no triggered buffer, PM, regulator, or interrupt integration.

## Integration Points
It binds `sensirion,sgp40` via OF or I2C ID. Userspace can read `in_resistance_raw`, `in_concentration_voc_input`, set output temperature/humidity values, and set `in_resistance_calibbias`.

## Risks
VOC index calculation is an approximation and depends strongly on user-provided compensation and bias. The fixed-point exponential path must avoid overflow. Measurement has a fixed 30 ms delay and treats short transfers as `-EIO`. Compensation writes are range-checked but not persisted across reload.

## Test/Build Signals
Build requires I2C and IIO. Runtime validation includes successful raw resistance reads with CRC, processed VOC index reads, compensation range rejection, calibration bias range rejection, and stable default behavior after probe.
