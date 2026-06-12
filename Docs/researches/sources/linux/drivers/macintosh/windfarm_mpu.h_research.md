# Research: sources/linux/drivers/macintosh/windfarm_mpu.h

## Purpose
`windfarm_mpu.h` defines the Apple MPU EEPROM calibration structure used by G5 Windfarm drivers. It supplies CPU thermal and fan calibration constants such as target/max temperatures, PID gains, fan min/max RPMs, pump hints, and diode calibration.

## Important APIs/Data Structures
The central structure is `struct mpu_data`, a packed-by-layout representation of a 0xa0-byte EEPROM payload. Fields used by the listed drivers include `padjmax`, `ttarget`, `tmax`, `pmaxh`, `tguardband`, `pid_gp`, `pid_gr`, `pid_gd`, `rminn_intake_fan`, `rmaxn_intake_fan`, `rminn_exhaust_fan`, `rmaxn_exhaust_fan`, and `processor_part_num`. The only helper is `wf_get_mpu(int cpu)`.

## Control Flow
`wf_get_mpu()` builds a fixed OF path for CPU 0 or CPU 1, finds the `cpuid@...` node, reads its `cpuid` property, drops the node reference, and returns a pointer to the property data. It relies on immutable PowerMac OF data rather than copying the property.

## Dependencies
The header depends on OF node lookup and property access. It is included by FCU control and machine policy modules that need MPU calibration.

## Integration Points
`windfarm_fcu_controls.c` uses MPU data to constrain CPU fan and pump controls. `windfarm_pm72.c` and `windfarm_rm31.c` use it to initialize CPU PID loops and overtemperature thresholds.

## Risks
The helper hard-codes `/u3@0,f8000000/i2c@f8001000/cpuid@a...` paths and only handles two CPU positions. It knowingly returns a property pointer after dropping the node reference; the comment says this is acceptable for non-hotpluggable PowerMac device trees but it would be unsafe in a removable-node environment. The structure layout assumes Apple firmware property format stability.

## Test/Build Signals
Build coverage comes from any module including this header. Runtime validation should ensure `wf_get_mpu(0)` and `wf_get_mpu(1)` return data on supported machines and fail cleanly on unsupported paths. PID setup logs in `pm72`/`rm31` are practical signals that the calibration fields were parsed.
