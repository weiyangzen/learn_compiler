# Research: sources/linux/drivers/power/supply/huawei-gaokun-battery.c

## Purpose
Implements Huawei Matebook E Go EC-backed adapter and battery power supplies. It reads AC adapter state, battery identity, battery status/info blocks, smart-charge thresholds, and exposes additional sysfs controls for adaptive charge and smart-charge delay.

## Important APIs/Data Structures
`struct gaokun_psy` stores the EC pointer, device, notifier, adapter and battery supplies, cache timestamp, packed battery status/info blocks, string buffers, cached charge status, online state, and presence flag. Packed structs mirror EC word-data blocks at `0x90` and `0xA0`.

## Control Flow
Probe registers a USB-C adapter supply, then a battery supply with extra attribute groups, initializes presence/info/string data, and registers an EC notifier. Adapter property reads refresh EC adapter status. Battery property reads cache status for two seconds, return converted EC fields, and read smart-charge thresholds on demand. Threshold writes fetch the smart-charge buffer, adjust start/end ordering, and write it back. Notifier events refresh adapter, status, or info and call `power_supply_changed()`.

## Dependencies
Depends on the Huawei Gaokun EC platform API, auxiliary bus, notifier API, little-endian conversion helpers, sysfs attributes, and power-supply core.

## Integration Points
Registers as auxiliary driver `GAOKUN_DEV_PSY` under `GAOKUN_MOD_NAME`. Supplies are named `gaokun-ec-adapter` and `gaokun-ec-battery`; the adapter is listed as supplying the battery.

## Risks
Several EC registers and event meanings are partially inferred in comments. `gaokun_psy_get_bat_present()` sends an initialization write before reading presence. Charge status switch matches exact byte values rather than bit combinations, so combined status bits may log unknown. Threshold adjustment can create out-of-range values near 0 or 100 if firmware rejects edge cases.

## Test/Build Signals
Build hook is `module_auxiliary_driver()` with `MODULE_DEVICE_TABLE(auxiliary, ...)`. Runtime checks should cover EC event-driven uevents, two-second battery status cache, adapter online/USB-C type, identity string fixup, smart-charge threshold reads/writes, and sysfs `battery_adaptive_charge` and `smart_charge_delay`.
