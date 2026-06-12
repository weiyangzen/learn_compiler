# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-i2c.c

## Purpose
This file provides a small interrupt-driven I2C master driver for XGBE sideband devices such as SFP EEPROMs, GPIO expanders, and I2C redrivers. It is not registered as a generic Linux I2C adapter; instead it is exposed through the driver's `struct xgbe_i2c_if` callback table.

## Important APIs and Data Structures
- `struct xgbe_i2c_op` describes a single target, command type, buffer, and length.
- `struct xgbe_i2c_op_state` tracks the active operation, remaining Tx/Rx bytes, buffers, return code, and abort source.
- `xgbe_i2c_xfer()` is the synchronous transfer entry point.
- `xgbe_i2c_start()`, `xgbe_i2c_stop()`, and `xgbe_i2c_init()` manage controller and IRQ lifetime.
- `xgbe_init_function_ptrs_i2c()` exports `i2c_init`, `i2c_start`, `i2c_stop`, `i2c_xfer`, and combined-ISR callbacks.

## Control Flow
Initialization disables interrupts, disables the controller, reads FIFO feature sizes from `IC_COMP_PARAM_1`, configures master/restart/standard-speed mode, and clears interrupts. `xgbe_i2c_xfer()` serializes callers with `pdata->i2c_mutex`, disables the master, sets target address, initializes operation state, clears interrupts, enables the master, enables I2C interrupts, and waits for `pdata->i2c_complete`.

The ISR path reads raw interrupt status, clears abort/stop interrupts, records abort cause, drains Rx FIFO for reads, fills Tx FIFO for writes or read commands, and completes the transfer on error or STOP detect. Separate IRQ lines use `devm_request_irq()` and optional bottom-half work; combined IRQ mode calls `xgbe_i2c_combined_isr()` from the main interrupt path.

## Dependencies
The code depends on DesignWare-style I2C registers and XGBE XI2C access macros. It uses Linux completions, mutexes, workqueues, IRQ APIs, and `usleep_range()`. It also relies on version data for interrupt reissue support through `XP_INT_REISSUE_EN`.

## Integration Points
- The PHY v2 implementation calls `pdata->i2c_if.i2c_xfer()` for SFP EEPROM, SFP GPIO, external SFP PHY-over-I2C, and I2C redriver access.
- `xgbe-main.c` installs the callback table before PHY initialization.
- PCI and platform probe paths populate `pdata->i2c_irq` and name fields; shared IRQ mode routes I2C service through the combined interrupt handler.

## Risks
Transfer completion depends on interrupts; masked, lost, or unreissued interrupts become one-second timeouts. The controller is disabled and re-enabled for each transfer, so callers must tolerate bus reset behavior. Abort handling maps some controller-specific abort sources to `-ENOTCONN` or `-EAGAIN`; retry policy lives partly in PHY v2 helper code. Shared sideband buses also require PHY v2 communication ownership around higher-level operations.

## Test and Build Signals
Build signals include XI2C register macro availability and callback signatures. Runtime signals include successful SFP EEPROM reads, GPIO reads for module presence, redriver writes, transfer retries after arbitration loss, timeout logging for missing devices, and correct operation with both separate I2C IRQs and combined IRQ mode.
