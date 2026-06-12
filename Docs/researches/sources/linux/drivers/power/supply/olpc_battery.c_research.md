# Research: sources/linux/drivers/power/supply/olpc_battery.c

## Purpose
This file implements AC and battery power_supply devices for One Laptop Per Child XO systems. It talks to the OLPC embedded controller to expose AC online state, battery status, health, chemistry, capacity, voltage/current, temperature, charge counter, serial number, and raw battery EEPROM/error sysfs data.

## Important APIs/Data Structures
`struct olpc_battery_data` stores the AC and battery `power_supply` handles, a serial-number buffer, and protocol flags for newer EC behavior and endian layout. `olpc_ac_desc` describes the mains supply. `olpc_bat_desc` is filled at probe with either XO-1 or XO-1.5 property arrays.

The file defines EC command IDs such as `EC_BAT_STATUS`, `EC_BAT_VOLTAGE`, `EC_BAT_CURRENT`, `EC_BAT_SOC`, `EC_BAT_EEPROM`, and `EC_BAT_ERRCODE`, plus bit definitions for status and error bytes. Helpers such as `olpc_bat_get_status`, `olpc_bat_get_health`, `olpc_bat_get_mfr`, `olpc_bat_get_tech`, and `ecword_to_cpu` translate EC data into power_supply values.

## Control Flow
Probe verifies the EC by reading firmware revision, detects XO-1.75 or newer EC protocol behavior, rejects too-old EC firmware, registers the AC power_supply, selects the battery property list based on device-tree compatibility, registers the battery power_supply with extra sysfs groups, and enables wakeup capability when EC wake sources are available.

AC property reads issue `EC_BAT_STATUS` and return the AC bit. Battery property reads first read `EC_BAT_STATUS`, return `-ENODEV` for absent batteries except `PRESENT`, then dispatch by property. Numeric measurements are scaled from EC units into power_supply units; string properties are decoded from EEPROM or serial bytes. Raw EEPROM reads are exposed through a binary `eeprom` attribute, and the raw EC error code is exposed through an `error` attribute.

Suspend programs EC wake sources based on whether the AC and battery power_supply devices are wakeup-enabled.

## Dependencies
The driver depends on the OLPC EC interface (`olpc_ec_cmd`, EC wake helpers, EC firmware revision command), platform device/OF matching, the power_supply class, sysfs attribute groups, and endian helpers. It does not use regmap or IRQs directly.

## Integration Points
It provides two power_supply devices, `olpc_ac` and `olpc_battery`, for generic power-management userspace and APM compatibility via `use_for_apm`. It integrates with OLPC EC firmware for all data and wakeup control, and with device tree for XO model/protocol selection.

## Risks
Most values come from synchronous EC commands; EC communication failures directly fail property reads. Battery presence is checked before most reads, but the code intentionally tolerates a remove-after-check race by relying on last-known EC values. Manufacturer/chemistry-specific design capacity and voltage tables are hard-coded, so unknown EEPROM type values return `-EIO`. Endianness depends on detected platform/protocol, and wrong detection would corrupt all 16-bit measurements.

## Test/Build Signals
Build with OLPC EC and power_supply support. Runtime signals include successful EC firmware read, registration of `olpc_ac` and `olpc_battery`, correct XO-1 versus XO-1.5 ambient-temperature attribute selection, readable `eeprom` and `error` sysfs files, sane voltage/current/temperature scaling, and suspend configuring EC wake sources according to device wakeup settings.
