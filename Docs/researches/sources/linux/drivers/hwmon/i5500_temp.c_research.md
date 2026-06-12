# Research: sources/linux/drivers/hwmon/i5500_temp.c

## Purpose

This PCI hwmon driver exposes the Intel 5500/5520/X58 chipset thermal sensor. It reports one temperature input, threshold values, and max/critical alarm bits from PCI configuration registers.

## Important APIs/Data Structures

- `i5500_read()` is the sole hwmon read callback and maps hwmon temperature attributes to PCI config register reads.
- `i5500_chip_info` defines a chip channel with `HWMON_C_REGISTER_TZ` and one temperature channel with input, max, max hysteresis, critical, and alarm attributes.
- PCI register constants name threshold, control, status, and timer registers from the chipset datasheet.

## Control Flow

- `i5500_temp_probe()` enables the PCI device with `pcim_enable_device()`, reads sensor status/timer registers to detect a disabled sensor, and registers a hwmon device named `intel5500`.
- Temperature input reads combine high threshold and signed offset/status register values, reporting 0.5-degree-C resolution as millidegrees.
- Threshold reads report raw threshold register values scaled by 500.
- Alarm reads return selected bits from `REG_CTSTS`.

## Dependencies

- PCI device matching and configuration-space access.
- hwmon generated channel registration.
- Thermal-zone registration through `HWMON_C_REGISTER_TZ` in the chip channel.

## Integration Points

- PCI ID is Intel vendor with device `0x3438`.
- User-visible hwmon attributes include `temp1_input`, `temp1_max`, `temp1_max_hyst`, `temp1_crit`, `temp1_max_alarm`, and `temp1_crit_alarm`.
- The hwmon device is parented to the PCI device and uses the parent PCI config space for all reads.

## Risks

- The disabled-sensor heuristic checks `tsfsc == 0x7F` and `tstimer == 0x07D30D40`; unusual firmware state could produce false positives or negatives.
- Register values are trusted as threshold units of 0.5 C; no sanity bounds are applied.
- There are no write callbacks, so thresholds are read-only even if hardware could support updates.

## Test/Build Signals

- Build should resolve PCI and hwmon APIs and the thermal chip-channel flag.
- Probe tests should cover PCI enable failure, disabled-sensor detection, and normal hwmon registration.
- Runtime tests should verify config-space reads for each attribute and alarm bit mapping.
- Thermal integration can be checked by ensuring the generated temperature input is available for OF thermal registration when applicable.
