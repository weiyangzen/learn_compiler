# Research: sources/linux/drivers/iio/adc/ep93xx_adc.c

## Purpose
This driver exposes the Cirrus Logic EP93xx SoC ADC as an IIO direct-mode voltage device. It supports eight voltage channels, reports raw conversion values, and supplies fixed offset and scale metadata derived from the EP93xx ADC range and typical 3.3 V supply.

## Important APIs and Data Structures
`struct ep93xx_adc_priv` stores the ADC clock, MMIO base, last selected channel, and a mutex for serialized conversions. `ep93xx_adc_channels` defines the eight `IIO_VOLTAGE` channels with datasheet names and switch-register settings. The `ep93xx_adc_info` IIO ops table provides `read_raw`.

## Control Flow
`ep93xx_adc_probe()` allocates the IIO device, maps registers, gets and enables the ADC clock, optionally sets the ADC clock from the parent rate, initializes channel metadata, and registers the device. `ep93xx_read_raw()` handles raw reads by locking, switching channels through the software-lock register sequence when needed, delaying for settling, reading `EP93XX_ADC_RESULT` to start conversion, waiting long enough to respect maximum conversion rate, then polling `EP93XX_ADC_SDR` until the signed result is ready or a short timeout expires.

## Dependencies
The code depends on platform MMIO resources, a clock provider, IIO core registration, mutexes, local IRQ masking for the unlock/write switch sequence, and optional high-resolution timers for `usleep_range()` instead of busy `udelay()`.

## Integration Points
Device tree binding uses `cirrus,ep9301-adc`. The driver registers as `ep93xx-adc` and exposes direct IIO sysfs reads for raw, scale, and offset. It uses `module_platform_driver()`.

## Risks
The switch register must be unlocked and written without interruption, so the driver disables local IRQs for that critical sequence. Conversion timing is polling based because the hardware starts conversions on reads and requires caller-enforced rate limiting. Scale is based on a typical supply voltage, not a measured regulator.

## Test and Build Signals
Successful build requires clock, IIO, platform, OF, and MMIO APIs. Runtime smoke signals are successful probe, no "Cannot enable clock" errors, raw reads returning `IIO_VAL_INT`, and no "Conversion timeout" warnings under repeated channel reads.
