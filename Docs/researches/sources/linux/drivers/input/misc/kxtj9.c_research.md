# Research: sources/linux/drivers/input/misc/kxtj9.c

## Purpose
`kxtj9.c` is an I2C input driver for Kionix KXTJ9 accelerometers. It reports X/Y/Z acceleration as absolute input axes using either interrupt-driven data-ready reporting or input-polled reporting.

## Important APIs/Data Structures
`struct kxtj9_data` stores the I2C client, copied `kxtj9_platform_data`, input device, last poll interval, data shift for selected g-range, and cached control-register values. `kxtj9_odr_table[]` maps poll intervals to output data rate register masks. The driver relies on platform data for axis mapping, axis negation, g-range, resolution, initial/min intervals, and optional board power hooks.

## Control Flow
Probe validates I2C functionality, requires platform data, calls optional board init, verifies the chip via `WHO_AM_I`, configures an input device, sets ABS axes, and either sets up polling or requests a rising threaded IRQ. Opening the input device powers on the chip, writes control registers, applies g-range, enables output, updates ODR, and clears initial interrupt state. Polling or IRQ handling reads six bytes from `XOUT_L`, maps and shifts axes, applies negation, and syncs input events. The `poll` sysfs attribute is visible only in IRQ mode and changes the ODR while holding the input mutex and disabling IRQ.

## Dependencies
The driver depends on I2C transfers and SMBus byte access, Linux input polling helpers, threaded IRQ support, platform data from `linux/input/kxtj9.h`, and optional PM sleep hooks. It does not use OF properties directly in this file.

## Integration Points
Board integration is through platform data and optional power/init/exit callbacks. Input consumers see `ABS_X`, `ABS_Y`, and `ABS_Z`. In IRQ mode, `client->irq` and the sysfs `poll` attribute determine data-ready behavior and output rate selection.

## Risks
The driver cannot probe without platform data, which limits devicetree-only systems unless glue supplies it. `kxtj9_i2c_read()` returns the number of I2C messages transferred, and the report path only treats negative errors as failures, so short transfers are not explicitly rejected. Changing ODR writes `CTRL_REG1` off and on, which can race with active reporting if locking is wrong. Power hooks are board-specific and can make verify/open/resume fail.

## Test/Build Signals
Build signals include input polling, I2C, IRQ, and platform-data header availability. Runtime checks should cover successful WHO_AM_I values `0x07` or `0x08`, correct axis mapping/negation, IRQ and polling modes, sysfs poll updates in IRQ mode, open/close power transitions, and suspend/resume while the input device is enabled.
