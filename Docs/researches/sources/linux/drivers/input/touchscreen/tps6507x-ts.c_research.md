# Research: sources/linux/drivers/input/touchscreen/tps6507x-ts.c

## Purpose
`tps6507x-ts.c` implements a polled touchscreen driver for the 10-bit touch interface in TI TPS6507x PMIC/MFD devices. It reads pressure and coordinates through the PMIC ADC and reports single-touch ABS_X/Y/pressure plus BTN_TOUCH.

## Important APIs/Data Structures
`struct ts_event` stores one X/Y/pressure sample. `struct tps6507x_ts` stores the device, input device, parent `tps6507x_dev`, physical path, current sample, minimum pressure threshold, and pen-down state. The driver uses parent MFD `read_dev` and `write_dev` callbacks for register access. `tps6507x_adc_conversion()` routes the ADC input, starts conversion, busy-waits for completion, and reads the 10-bit result; `tps6507x_adc_standby()` returns the ADC to standby and waits for the touch interrupt bit to clear.

## Control Flow
Probe gets the parent MFD and board platform data, allocates state/input, reads optional touchscreen init data for pressure threshold, poll period, and input IDs, configures input axes and BTN_TOUCH, places the ADC in standby, sets up input polling, and registers input. The polling callback reads pressure, determines pen-down from `min_pressure`, reports release transitions, and when pressed reads X and Y, reports coordinates, pressure, and BTN_TOUCH. It always attempts to return the ADC to standby at the end.

## Dependencies
The driver depends on the TPS6507x MFD core and legacy platform data (`tps6507x_board` and `touchscreen_init_data`), input polling, and PMIC register definitions. It does not use OF properties directly.

## Integration Points
It registers as platform driver `tps6507x-ts`, normally instantiated by the TPS6507x MFD. Input is identified as `BUS_I2C` and named `TPS6507x Touchscreen`. Board files can set vendor/product/version, minimum pressure, and poll period.

## Risks
ADC conversion waits in a tight loop until the START_CONVERSION bit clears, with no explicit timeout. Probe requires legacy platform data; missing `tps6507x_board` returns `-ENODEV`. Errors while returning to standby are ignored in the polling callback. Pressure threshold tuning is board-specific and can cause missed light touches or false presses.

## Test/Build Signals
Build with TPS6507x MFD and touchscreen support. Runtime tests should cover platform-data presence and absence, poll-period configuration, pressure threshold transitions, ADC standby after every poll, release event reporting after a prior press, and parent MFD read/write error propagation.
