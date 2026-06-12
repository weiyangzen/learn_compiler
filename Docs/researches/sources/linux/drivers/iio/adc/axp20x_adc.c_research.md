# Research: sources/linux/drivers/iio/adc/axp20x_adc.c

## Purpose

This file implements an IIO ADC driver for multiple X-Powers PMIC families: AXP192, AXP209/AXP20x, AXP221/AXP22x, AXP717, and AXP813. It exposes PMIC voltage, current, temperature, GPIO ADC, thermistor, battery, VBUS, and related channels through direct-mode IIO reads, and registers IIO maps used by power-supply consumers.

## Important APIs/Data Structures

The main private state is `struct axp20x_adc_iio`, containing the parent PMIC `regmap` and selected `struct axp_data`. `struct axp_data` is the variant descriptor; it selects the `iio_info`, channel table, ADC enable registers/masks, optional sample-rate callback, and default IIO maps.

Variant-specific channel arrays are defined for AXP192, AXP20x, AXP22x, AXP717, and AXP813 with macros `AXP20X_ADC_CHANNEL` and `AXP20X_ADC_CHANNEL_OFFSET`. The driver provides separate `read_raw` functions per variant because ADC width, scale, offset, and special muxing differ. AXP192/AXP20x also provide `write_raw` support for GPIO input voltage offset selection.

The platform and OF match tables bind compatible strings and platform ids to `axp_data`. The `iio_map` arrays connect ADC labels such as `vbus_v`, `batt_v`, and `batt_chrg_i` to power-supply consumer channel names.

## Control Flow

Probe gets the parent `axp20x_dev` from the MFD parent, allocates an IIO device, selects variant data from firmware match data or platform id, assigns channels and callbacks, enables variant ADC blocks by writing `adc_en1` and optionally setting `adc_en2` bits, optionally programs the ADC rate to 100 Hz, registers IIO maps, and registers the IIO device.

Raw reads use variant-specific helpers. AXP192 and AXP20x read 12-bit or 13-bit variable-width values depending on channel; AXP22x and AXP813 read 12-bit values; AXP717 reads 14-bit big-endian-like register pairs and first selects the shared generic ADC data source for TS, die temperature, VMID, or backup battery channels.

Scale and offset reporting is implemented with per-variant lookup switches. AXP192/AXP20x voltage channels distinguish ACIN, VBUS, GPIO, battery, IPSOUT, and TS scales; currents use known microamp-per-LSB scales. Temperature channels report fixed scale and offsets. AXP717 currently reports simple integer scale and deliberately leaves some channels without known offset data. Writes on AXP192/AXP20x update GPIO input range bits for 0 V or 0.7 V offset.

Remove unregisters the IIO device and maps, then disables the ADC enable registers that probe enabled.

## Dependencies

The driver depends on the parent AXP20x MFD/regmap implementation, platform or OF device matching, IIO core, IIO machine maps, bitfield helpers, unaligned access helpers, and PMIC register definitions from `linux/mfd/axp20x.h`. It does not use interrupts or buffers.

## Integration Points

This driver is an MFD child of X-Powers PMIC drivers. Its IIO maps are consumed by USB power supply, AC power supply, battery power supply, and similar PMIC subdrivers. Userspace can read raw, scale, and offset attributes according to each channel's `info_mask_separate`.

Variant matching is split between OF compatible strings (`x-powers,axp*-adc`) and platform device ids, so both DT and MFD-created platform devices can bind.

## Risks

The variant tables encode many hardware-specific details; incorrect channel enum/index reuse can expose wrong sysfs names or wrong scales. AXP717 uses a shared `AXP717_ADC_DATA_SEL` mux for several logical channels, so concurrent reads would need serialization if future paths add buffering or parallelism. Probe ignores return values from ADC enable/rate writes in the current code path, so failed PMIC register writes may only show up as later read failures.

Scale/offset comments note unknown AXP717 information, so adding processed consumers for those channels should be done conservatively. The AXP20x charging-current width has an explicit datasheet correction, making future "cleanup" based only on datasheets risky.

## Test/Build Signals

Build coverage should enable the AXP20x MFD and IIO ADC driver for all variant ids. Runtime signals include successful IIO map registration, raw reads returning plausible widths per variant, scale/offset sysfs attributes matching channel info masks, GPIO offset writes on AXP192/AXP20x accepting only `0` and `700000`, and remove disabling ADC enable registers. Variant DT/platform matching should be tested for each `axp_data` entry.
