# Research: sources/linux/drivers/input/touchscreen/stmpe-ts.c

## Purpose
`stmpe-ts.c` implements the touchscreen cell driver for STMPE MFD devices with touchscreen/ADC blocks. It configures STMPE touch hardware, handles FIFO threshold IRQs, reports single-touch X/Y/pressure events, and uses delayed work to detect releases around known hardware/FIFO issues.

## Important APIs/Data Structures
`struct stmpe_touch` holds the parent `struct stmpe`, input device, delayed work item, device pointer, touchscreen properties, and hardware tuning parameters such as averaging, touch-detect delay, settling, Z fraction, and drive current. The driver uses STMPE MFD helpers: `stmpe_enable()`, `stmpe_disable()`, `stmpe_set_bits()`, `stmpe_reg_write()`, `stmpe_reg_read()`, `stmpe_block_read()`, and `stmpe811_adc_common_init()`.

## Control Flow
Probe gets the parent MFD state, obtains the `FIFO_TH` IRQ, allocates state/input, reads optional OF tuning properties, initializes delayed work, requests a threaded IRQ, initializes hardware, sets input open/close callbacks, configures ABS_X/Y/pressure and BTN_TOUCH, parses touchscreen properties, and registers input. The IRQ handler cancels pending release work, disables the TSC, reads four XYZ bytes, reports touch-down with pressure, resets FIFO, re-enables TSC, and schedules delayed work. The delayed work polls touch-detect status for a short timeout, resets FIFO, reports pressure zero and BTN_TOUCH release.

## Dependencies
The driver depends on the STMPE MFD core, platform device cells, I2C-style input bus identity, threaded IRQs, delayed workqueue support, OF properties, and input touchscreen helpers.

## Integration Points
It registers as platform driver `stmpe-ts` and is normally instantiated by the STMPE MFD driver. OF properties with `st,*` names tune both ADC common settings on the parent STMPE and touchscreen-specific fields. The input device exposes single-touch ABS_X, ABS_Y, ABS_PRESSURE, and BTN_TOUCH.

## Risks
Several code comments document silicon/FIFO bugs; the driver works around them by disabling the TSC during reads, flushing FIFO, and polling for release. `stmpe_block_read()` and `stmpe_set_bits()` return values in the IRQ path are mostly not checked, so transient bus errors can result in stale or missing events. Release detection is delayed by 50 ms and can be affected by stuck touch-detect status. Remove disables only the touchscreen block, while initialization enabled touchscreen and ADC blocks.

## Test/Build Signals
Build with STMPE MFD and touchscreen cell support. Runtime tests should verify MFD cell instantiation, FIFO threshold IRQ delivery, touch-down and delayed release events, OF tuning property parsing, input close canceling delayed work and disabling TSC, and behavior after repeated touches that stress FIFO reset handling.
