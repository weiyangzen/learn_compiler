# Research: sources/linux/drivers/iio/adc/axp288_adc.c

## Purpose

This file implements the direct-mode IIO ADC driver for the X-Powers AXP288 PMIC. It exposes raw readings for the TS pin, PMIC temperature, general-purpose ADC, battery charge/discharge current, and battery voltage, and provides IIO maps for AXP288 battery, charger, PMIC, and GPADC consumers.

## Important APIs/Data Structures

The private state is `struct axp288_adc_info`, containing the parent PMIC regmap, IRQ number, a mutex protecting ADC access, and whether the TS pin ADC is enabled. Channel definitions in `axp288_adc_channels` map each IIO channel to PMIC register addresses from the AXP20x/AXP288 MFD headers. `axp288_adc_default_maps` maps datasheet channel names to consumer devices and channel labels.

The IIO integration surface is `axp288_adc_read_raw`, registered through `axp288_adc_iio_info`. Platform binding is via the `platform_device_id` entry `axp288_adc`.

## Control Flow

Probe allocates the IIO device, obtains the parent `axp20x_dev` regmap, gets the platform IRQ, calls `axp288_adc_initialize`, registers default IIO maps, initializes the lock, and registers the IIO device in direct mode.

Initialization optionally applies DMI-based TS bias overrides for specific systems with broken firmware, reads the ADC enable register to determine whether the TS pin is enabled, programs TS current-source behavior accordingly, and enables all ADCs except TS so charger/fuel-gauge behavior is not disturbed.

Raw reads are serialized by `info->lock`. Before reading the GPADC channel, `axp288_adc_set_ts` may temporarily switch the TS current source from always-on to on-demand, waits for settling, reads two ADC bytes and composes a 12-bit value, then attempts to restore the TS current source to always-on.

## Dependencies

The driver depends on the AXP20x MFD parent and regmap, platform device creation, DMI matching for firmware quirks, and IIO core/machine map support. Register addresses and PMIC enable bits come from `linux/mfd/axp20x.h`.

## Integration Points

The mapped IIO channels are intended for the AXP288 battery, charger, PMIC, and system temperature consumers. The driver deliberately keeps the ADC enabled across suspend because disabling it can affect internal fuel-gauge functionality.

DMI quirks integrate platform-specific firmware knowledge by changing the TS bias current on Lenovo Ideapad 100S and Nuvision Solo 10 Draw systems.

## Risks

The TS current source is shared with GPADC and battery thermistor use. A failed restore after GPADC reads is logged but the read value is still returned, so downstream charger/fuel-gauge behavior could be affected by persistent current-source mode changes. The driver exposes only raw values; consumers must know conversion formulas.

The probe stores an IRQ but does not request or use it in this file. The ADC enable mask intentionally excludes TS, so assumptions that all channels are force-enabled would be wrong.

## Test/Build Signals

Build coverage requires the AXP288/AXP20x MFD and IIO. Runtime validation should check that probe enables the expected ADC bits without changing TS enable state, DMI bias overrides apply only on matching machines, GPADC reads return nonzero only when TS current-source switching works, and mapped consumers can resolve all six IIO maps.
