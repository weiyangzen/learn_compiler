# Research: sources/linux/drivers/macintosh/windfarm_lm87_sensor.c

## Purpose
`windfarm_lm87_sensor.c` exposes selected LM87 internal temperature readings as Windfarm sensors for Xserve G5 (`RackMac3,1`). Although LM87 has many channels, this driver only exports the internal temperature channels needed by the RackMac thermal policy.

## Important APIs/Data Structures
`struct wf_lm87_sensor` binds an I2C client to an embedded `wf_sensor`. `wf_lm87_read_reg()` implements retrying byte register reads with `i2c_master_send()` and `i2c_master_recv()`. `wf_lm87_ops` uses `wf_lm87_get()` to return the internal temperature register as 16.16 fixed-point Celsius.

## Control Flow
Module init exits unless the machine is compatible with `RackMac3,1`. Probe scans child OF nodes for an `int-temp` node with a `location` containing `DIMM` or `Processors`, maps those to `dimms-temp` or `between-cpus-temp`, allocates the sensor, and registers it. Removal nulls the I2C pointer and unregisters the Windfarm sensor.

## Dependencies
The driver depends on I2C master transfers, OF child-node traversal, PowerMac machine compatibility checks, and `windfarm.h`.

## Integration Points
`windfarm_rm31.c` expects `dimms-temp` for DIMM-based CPU fan clamping. The `between-cpus-temp` sensor is exposed for Xserve thermal observation or future policy use. Windfarm core handles notifier delivery and sysfs exposure.

## Risks
Only two location patterns are recognized; other LM87 placements are ignored. `wf_lm87_read_reg()` retries up to ten times, which improves tolerance but can add latency under bus faults. The driver is machine-gated to RackMac3,1, so compile tests alone will not exercise probe on other systems.

## Test/Build Signals
Build tests need I2C and OF APIs. Runtime signals include successful registration of `dimms-temp` on Xserve G5, correct `-ENODEV` when not on RackMac3,1, and robust logging/`-EIO` behavior after repeated I2C transfer failures.
