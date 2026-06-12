# Research: sources/linux/drivers/hwmon/pmbus/pli1209bc.c

## Purpose
This file supports the Vicor PLI1209BC digital supervisor. It exposes two PMBus pages, while page 1 carries the useful BCM telemetry and optional regulator control for `vout2`.

## Important APIs/Data Structures
`pli1209bc_plat_data` sets `PMBUS_NO_CAPABILITY` because capability probing is unsafe when the current page is not 0. `pli1209bc_info` defines two pages, direct coefficients for voltage/current/power/temperature, page-1 functionality, a custom read-word callback, a write delay, and an optional regulator descriptor.

## Control Flow
`pli1209bc_probe()` attaches platform data and calls `pmbus_do_probe()`. `pli1209bc_read_word_data()` rescales `READ_POUT`, returns zero for VOUT and temperature when `STATUS_WORD` shows power-good is false, and otherwise falls back to generic PMBus reads.

## Dependencies
The driver depends on PMBus core, I2C, optional regulator support, clamp/sign-extension helpers, and a required inter-write delay.

## Integration Points
It binds via I2C id `pli1209bc` and OF compatible `vicor,pli1209bc`. Optional `CONFIG_SENSORS_PLI1209BC_REGULATOR` exposes a PMBus regulator on page/id 1.

## Risks
Returning zero for invalid off-state readings avoids false errors but can hide distinction between real zero and unavailable telemetry. Page-0 capability probing is disabled globally, so future device capabilities would need explicit declaration.

## Test/Build Signals
Build should cover regulator and non-regulator configurations. Runtime signals include no false PEC enablement during probe, page-1 hwmon attributes, correct POUT scaling, and zeroed VOUT/temp when the BCM is off.
