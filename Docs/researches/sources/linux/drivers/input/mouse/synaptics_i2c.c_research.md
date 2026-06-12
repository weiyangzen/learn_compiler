# Research: sources/linux/drivers/input/mouse/synaptics_i2c.c

## Purpose

This file implements an older standalone Synaptics I2C touchpad driver. It talks directly to Synaptics register addresses over I2C, configures device control and interrupt registers, reports absolute/relative motion through the input subsystem, and supports either IRQ-driven or polling operation.

## Important APIs/Data Structures

- `struct synaptics_i2c` stores the I2C client, input device, delayed work, mutex, no-data timing, scan delay, IRQ/polling state, and maximum X/Y coordinates.
- Register helpers `synaptics_i2c_reg_get()`, `synaptics_i2c_reg_set()`, and `synaptics_i2c_word_get()` hide page-select and byte/word I2C access.
- Configuration helpers `synaptics_i2c_config()`, `synaptics_i2c_reset_config()`, and `synaptics_i2c_check_error()` program report rate, filtering, sensitivity, interrupt enablement, and reset recovery.
- Event helpers `synaptics_i2c_get_input()`, `synaptics_i2c_irq()`, and `synaptics_i2c_work_handler()` read data registers and emit input events.
- Driver callbacks include `synaptics_i2c_probe()`, `synaptics_i2c_open()`, `synaptics_i2c_close()`, suspend/resume callbacks, I2C/OF match tables, and the `module_i2c_driver()` registration.

## Control Flow

- Probe allocates private state and an input device, validates/configures the I2C client, reads device parameters, configures input ABS/REL capabilities, requests IRQ or sets up polling, and registers the input device.
- Opening the input device starts the worker or enables IRQ handling; closing cancels delayed work and disables active reporting paths.
- IRQ mode schedules or directly services reads when the device asserts attention; polling mode repeatedly calls the work handler at the configured scan rate.
- The worker checks for controller errors, reads interrupt request/status and position registers, reports events, then adapts the next delay based on recent data/no-data timing.
- Suspend closes or quiets the reporting path and resume reconfigures the device after reset/power-state changes.

## Dependencies

- Depends on I2C SMBus operations, Linux input core, delayed work, mutexes, IRQ helpers, module parameters, OF matching, and PM ops.
- Device behavior is described by local register constants for device control, F10 absolute/relative data, F20 interrupts, query registers, and sleep/reporting/filter bits.
- Module parameters (`no_decel`, `reduce_report`, `no_filter`, `polling_req`, `scan_rate`) alter runtime configuration without changing code.

## Integration Points

- Registers as an `i2c_driver` named `synaptics_i2c` with an I2C ID table and `of_match_table` for device-tree discovery.
- Exposes one Linux input device with touch coordinates, pressure/touch button state, relative motion, and configured axis limits.
- Integrates with system suspend/resume via `DEFINE_SIMPLE_DEV_PM_OPS`.

## Risks

- Page-select and register-width handling must be correct; stale page selection can redirect reads/writes to the wrong register bank.
- Polling/IRQ coexistence is controlled by module parameters and hardware IRQ availability, so timing bugs can cause missed data or excessive wakeups.
- Error recovery reconfigures the controller; incomplete reset handling can leave interrupts disabled or the device in a low-power mode.
- Axis maximum and feature bits are read from device queries; bad reads can expose invalid input ranges.

## Test/Build Signals

- Build signal: module compilation requires I2C, input, workqueue, IRQ, OF, and PM symbols used by the driver.
- Probe signal: successful input device registration and product/query register reads show the device is accessible.
- Runtime signal: IRQ or polling produces ABS_X/ABS_Y/pressure/touch events and relative motion as expected.
- Failure signal: repeated error-status handling, no-data polling backoff, probe `-ENODEV`, or no input after resume indicates register configuration or interrupt problems.
