# Research: sources/linux/drivers/hwmon/sfctemp.c

## Purpose
This platform driver supports the StarFive JH71x0 temperature sensor. It manages clocks, resets, sensor power/run state, and exposes temperature input plus an enable switch through hwmon.

## Important APIs/Data Structures
- `struct sfctemp` stores MMIO registers, sense/bus clocks, sense/bus resets, and enabled state.
- Register bit definitions control power-down, reset deassertion, run state, and raw DOUT extraction.
- `sfctemp_enable()` sequences clocks, resets, power-up, and conversion run.
- `sfctemp_convert()` applies the raw DOUT formula to millidegrees Celsius.

## Control Flow
Probe allocates state, maps MMIO, gets two clocks and two resets, asserts resets, registers a managed disable action, enables the sensor, and registers hwmon. Hwmon reads return enabled state or converted temperature; writes to `temp1_enable` call enable or disable. Disable stops conversion, powers down analog core, asserts resets, and disables clocks.

## Dependencies
The driver depends on platform resources, MMIO access, clock framework, reset controls, hwmon, OF matching, and microsecond delays.

## Integration Points
OF compatible strings `starfive,jh7100-temp` and `starfive,jh7110-temp` bind the driver. Hwmon registers chip thermal-zone support plus temp enable/input attributes.

## Risks
Temperature reads return `-ENODATA` if disabled. Enable/disable are not protected by a mutex, so concurrent sysfs accesses could race state and hardware sequencing. The fixed conversion constants assume the documented calibration formula. Probe starts the sensor automatically.

## Test/Build Signals
Build should include clk, reset, platform, and hwmon support. Runtime tests should cover successful enable/disable, missing clock/reset probe deferral, temp read while disabled, MMIO conversion values, managed cleanup on probe failure/unbind, and OF matching for both compatibles.
