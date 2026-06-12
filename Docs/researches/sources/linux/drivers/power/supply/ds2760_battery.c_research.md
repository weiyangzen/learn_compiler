# Research: sources/linux/drivers/power/supply/ds2760_battery.c

## Purpose
Implements a 1-Wire family driver for batteries containing a Dallas/Maxim DS2760 monitor. It reads voltage/current/temperature/capacity data, computes remaining capacity and time-to-empty, manages EEPROM-backed calibration fields, and registers a battery power supply per 1-Wire slave.

## Important APIs/Data Structures
`struct ds2760_device_info` caches raw DS2760 data, converted voltage/current/accumulator/temp values, capacity estimates, charge status, delayed monitor work, and PM notifier. Module parameters control cache time, PMOD, rated capacity, and current accumulator bootstrap.

## Control Flow
The 1-Wire `.add_slave` callback allocates state, configures the power-supply descriptor and DT/module-parameter settings, reads status, updates PMOD/rated capacity/current accumulator if requested, registers the battery, creates an ordered monitor workqueue, and registers a PM notifier. `ds2760_battery_read_status()` cache-throttles 1-Wire reads, parses raw registers, interpolates full/empty capacity by temperature, clamps percentage, and estimates life. Monitor work updates charge status from external supply state and current thresholds, then requeues every minute.

## Dependencies
Uses the 1-Wire subsystem, OF properties on 1-Wire devices, power-supply core, PM notifier, delayed workqueue, and DS2760 command protocol implemented in this file.

## Integration Points
Registers W1 family id `0x30`, OF compatible `maxim,ds2760`, a read-only `w1_slave` binary attribute, and a per-slave power supply named `ds2760-battery.<id>`.

## Risks
Global module parameters are shared across all devices. EEPROM writes for PMOD/rated/full capacity are persistent. 1-Wire read failure returns `1`, which callers often treat only as nonzero error-like behavior. Full-status detection depends on consecutive low-current samples and external supply reporting.

## Test/Build Signals
Build hook is `module_w1_family()` with `MODULE_ALIAS("w1-family-30")`. Runtime signals include `w1_slave` sysfs reads, writable `CHARGE_FULL` and `CHARGE_NOW` power-supply properties, PM suspend/resume notifier updates, and monitor-triggered charge-status uevents.
