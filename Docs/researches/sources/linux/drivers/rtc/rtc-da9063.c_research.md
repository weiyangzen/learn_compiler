# Research: sources/linux/drivers/rtc/rtc-da9063.c

## Purpose
`rtc-da9063.c` supports RTC blocks in compatible Dialog DA9063 and DA9062 PMIC variants. It abstracts variant register maps, enables the RTC and 32 kHz oscillator, handles alarms, and wires optional alarm IRQs as wake IRQs.

## Important APIs/Data Structures
`struct da9063_compatible_rtc_regmap` describes variant register addresses, masks, alarm layout, and data start offsets. `struct da9063_compatible_rtc` stores the RTC device, cached alarm time, parent regmap, selected config, and a synchronization flag. Variant configs include DA9063 AD, DA9063 BB, and DA9062 AA mappings. `da9063_rtc_ops` provides standard RTC callbacks.

## Control Flow
Probe requires an OF node, selects a config from match data or DA9063 variant code, gets the parent regmap, enables the RTC and crystal, clears alarm/tick status, reads initial alarm data, allocates an RTC in the 2000-2063 range, adjusts feature bits for minute-resolution alarms, optionally requests named IRQ `ALARM`, installs it as a wake IRQ, and registers the RTC. Time and alarm conversions use bit masks rather than BCD helpers. Alarm IRQ handling disables the alarm, sets `rtc_sync`, and reports `RTC_AF`; the next read may return the cached alarm time to hide a one-second synchronization delay.

## Dependencies
The driver depends on DA9062/DA9063 MFD register definitions, regmap, OF match data, platform IRQs, RTC core, and PM wake IRQ helpers.

## Integration Points
It binds OF compatibles `dlg,da9063-rtc` and `dlg,da9062-rtc` under driver name `DA9063_DRVNAME_RTC`. The parent PMIC MFD provides regmap and variant metadata. If no alarm IRQ exists with `-ENXIO`, the driver clears RTC alarm support.

## Risks
Variant configuration is central; a wrong mask or data-start offset corrupts time or alarm fields. DA9063 AD has minute-resolution alarm layout, requiring feature flags to prevent users expecting second precision. The `rtc_sync` workaround depends on cached `alarm_time` and one-second difference detection. IRQ request errors are logged but the code still attempts wake IRQ setup, so alarm availability must be verified.

## Test/Build Signals
Build should cover DA9062/DA9063 MFD headers, OF, regmap, PM wake IRQ, and RTC. Runtime checks should include variant detection, 2000-2063 range, minute-vs-second alarm precision, alarm IRQ/wake behavior, and read-time behavior immediately after alarm events.
