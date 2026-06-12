# Research: sources/linux/drivers/iio/dac/ti-dac5571.c

## Purpose
This file implements an I2C IIO DAC driver for TI single-channel and quad-channel 8/10/12 bit DACs, including DAC5571/DAC6571/DAC7571, DAC5573/4 family parts, and DAC081C081/DAC121C081. It exposes output raw values, regulator-derived scale, and per-channel powerdown configuration.

## Important APIs and Data Structures
`struct dac5571_spec` describes channel count and resolution. `struct dac5571_data` contains the I2C client, vref regulator, per-channel value and powerdown caches, selected spec, function pointers for single-vs-quad command formats, mutex, and DMA-aligned transfer buffer. `dac5571_cmd_single()`, `dac5571_cmd_quad()`, `dac5571_pwrdwn_single()`, and `dac5571_pwrdwn_quad()` encode the two wire protocols.

## Control Flow
Probe allocates the IIO device, gets match data, enables `vref`, chooses single or quad command hooks by `num_channels`, writes zero to every channel, and registers the IIO device. Raw writes validate resolution bounds and powered-down state before issuing the selected I2C command. Powerdown sysfs writes parse booleans, send either a powerdown command or restore the cached raw value, then update the per-channel state.

## Dependencies
The driver uses the I2C core, IIO core, firmware match data via `i2c_get_match_data()`, device properties through OF match data, and regulator APIs for supply enable and voltage scale.

## Integration Points
The OF and I2C ID tables map each part to a `dac5571_spec`. Userspace gets indexed output voltage channels with per-channel `raw`, shared `scale`, and per-channel `powerdown`/`powerdown_mode` attributes. The driver is registered with `module_i2c_driver()`.

## Risks
The probe path assumes usable firmware or ID match data; missing match data would leave `spec` invalid. I2C send helpers check for exact byte counts and convert short writes to `-EIO`. `powerdown_mode_available` is shared by type while the selected mode is per-channel, so sysfs semantics must be maintained carefully.

## Test/Build Signals
Build requires I2C, regulator, and IIO support. Runtime signals include regulator enable success, all configured channels initialized to zero, correct single/quad transfer lengths, raw range rejection, and powerdown restore preserving cached channel values.
