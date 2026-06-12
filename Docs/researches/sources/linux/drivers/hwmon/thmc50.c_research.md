# Research: sources/linux/drivers/hwmon/thmc50.c

## Purpose

This file implements an I2C hwmon driver for THMC50 and ADM1022 temperature monitor chips. It exposes two base temperature channels, optional ADM1022 third temperature channel, alarms/faults, critical limits, and one analog/PWM output.

## Important APIs and Data Structures

`struct thmc50_data` stores the client, dynamic groups, chip type, cache timing, third-channel flag, raw temperature limits, critical/default critical values, analog output, and alarm byte. Register arrays map input, min, max, critical, and default temperature registers. The `adm1022_temp3` module parameter lists adapter/address pairs where the ADM1022 third temperature channel should be enabled.

## Control Flow

Detection scans `0x2c..0x2e`, verifies SMBus byte support, checks company ID and revision/config shape, and optionally enables ADM1022 temp3 mode based on the module parameter. Probe allocates state, records chip type, initializes the chip by ensuring analog output is nonzero and clearing standby, adds the base group and optional temp3 group, and registers hwmon. Cache updates read temperatures, limits, selected critical/default registers, analog output, and the interrupt register after a chip-dependent timeout.

## Dependencies

The driver depends on I2C SMBus byte data, hwmon-sysfs groups, jiffies, mutexes, and module parameters.

## Integration Points

I2C IDs are `adm1022` and `thmc50`; detection uses `I2C_CLASS_HWMON` and the normal address list. The optional `temp3` group is exposed only when ADM1022 temp3 mode is enabled.

## Risks

Update reads do not check SMBus errors, so negative return values can be cached as sensor data. Store paths ignore write failures. Reading `THMC50_REG_INTR` clears alarms by hardware behavior. Critical values may come from default registers when the programmed bit is clear, making writes to max/min unrelated to critical behavior.

## Test and Build Signals

Build requires I2C and hwmon. Tests should cover detect paths for both company IDs, ADM1022 temp3 module parameter behavior, initialization from analog output zero and standby, cache time differences, alarm bit mappings, temp min/max stores, PWM output and `nFANOFF` bit behavior, and SMBus failure handling.
