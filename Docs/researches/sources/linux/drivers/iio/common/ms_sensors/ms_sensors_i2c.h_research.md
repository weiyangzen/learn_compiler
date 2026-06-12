# Research: sources/linux/drivers/iio/common/ms_sensors/ms_sensors_i2c.h

## Purpose
This header defines the shared state structures and function prototypes for Measurement Specialties I2C helper routines.

## Important APIs/Data Structures
`struct ms_ht_dev` contains an I2C client, mutex, and resolution index for humidity/temperature sensors. `struct ms_tp_hw_data` describes PROM length and max resolution for temperature/pressure sensors. `struct ms_tp_dev` contains client, mutex, hardware data, PROM coefficients, and resolution index. The header declares all common helper functions.

## Control Flow
The header has no executable flow. Consumer drivers populate these structures and call the helper functions implemented in `ms_sensors_i2c.c`.

## Dependencies
It includes I2C and mutex headers. Consumers also rely on exported symbols from the common helper object.

## Integration Points
This is the source-level contract between concrete MS-family IIO drivers and the common helper module.

## Risks
The function declaration `ms_sensors_show_serial()` has no implementation in the paired C file, so consumers must not call it unless another object provides it. PROM array size is fixed at 8 words, so hardware with different layouts must be represented carefully through `prom_len`.

## Test/Build Signals
Consumer build failures expose signature drift. Runtime validation is indirect through correct operation of drivers using these structures for humidity, temperature, pressure, heater, and serial helpers.
