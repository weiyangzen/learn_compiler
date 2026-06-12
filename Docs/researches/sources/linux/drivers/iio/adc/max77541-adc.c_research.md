# Research: sources/linux/drivers/iio/adc/max77541-adc.c

## Purpose
This file implements the IIO ADC child driver for the MAX77541 MFD. It exposes VSYS, VOUT1, VOUT2, and die-temperature readings from ADC data registers owned by the parent regmap.

## Important APIs/data structures
- `enum max77541_adc_range` maps VOUT range encodings to low, mid, and high scale values.
- `enum max77541_adc_channel` assigns logical IIO channel IDs for VSYS, VOUT1, VOUT2, and temperature.
- `max77541_adc_channels` defines three voltage channels and one temperature channel with raw/scale and temperature offset.
- `max77541_adc_scale()`, `max77541_adc_offset()`, and `max77541_adc_raw()` implement the IIO read paths using the parent regmap.

## Control flow
Probe allocates an IIO device whose private data is a pointer to the parent regmap, obtains that regmap with `dev_get_regmap(dev->parent, NULL)`, fills direct-mode IIO metadata and the fixed channel table, and registers the device.

Raw reads simply read the channel's ADC data register. Scale reads return a fixed 25 mV/count for VSYS, inspect `MAX77541_REG_M2_CFG1` range bits for VOUT1/VOUT2, and return fixed 1725 for temperature. Offset is only valid for temperature and converts absolute zero in millicelsius into ADC counts.

## Dependencies
The driver depends on the MAX77541 MFD header for register definitions and range-bit masks, a parent regmap, platform-device registration, IIO direct mode, bitfield helpers, and units constants.

## Integration points
It binds as the `max77541-adc` platform child device. The parent MFD must create the child and expose a regmap. Userspace sees named datasheet channels `vsys_v`, `vout1_v`, `vout2_v`, and `temp`.

## Risks
The probe path does not explicitly validate that `dev_get_regmap()` returned a non-NULL regmap before read callbacks use it. Both VOUT channels read the same mode register/range bits, so this assumes the MFD register layout uses shared range settings. Temperature offset and scale constants must remain aligned with the hardware ADC encoding.

## Test/build signals
Build signals include successful compilation against `linux/mfd/max77541.h` and platform-driver registration. Runtime signals include parent MFD child creation, non-NULL parent regmap, raw register reads for all four channels, VOUT scale changes matching range-bit changes, and correct temperature conversion using offset plus scale.
