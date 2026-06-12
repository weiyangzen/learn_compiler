# Research: sources/linux/drivers/i2c/busses/i2c-hix5hd2.c

## Purpose

`i2c-hix5hd2.c` implements the high-speed I2C controller used in HiSilicon Hix5hd2 SoCs. It is a byte-stepped interrupt-driven master driver with runtime power management and clock-rate based SCL programming.

## Important APIs and Data Structures

- `struct hix5hd2_i2c_priv` stores the adapter, active message, completion, byte indexes, stop policy, registers, clock, spinlock, current error, configured frequency, and transfer state.
- `enum hix5hd2_i2c_state` tracks init, read/write, stop, success, and error states.
- `hix5hd2_i2c_algorithm` exposes `.xfer = hix5hd2_i2c_xfer` and SMBus emulation minus quick transfers.
- Register helpers clear pending interrupts, enable/disable controller interrupts, set clock rate, reset the IP, and wait for bus idle.

## Control Flow

Probe reads `clock-frequency`, clamps to 400 kHz, maps registers, gets and enables the clock, initializes adapter fields, initializes locks/completions, programs the controller, requests the IRQ, enables runtime PM autosuspend, and registers the adapter. Runtime resume re-enables the clock and reinitializes registers; runtime suspend disables the clock.

Each message transfer sets software state, clears completion, writes the 8-bit address to the TX register, and emits `WRITE | START`. The IRQ handler clears pending bits, detects arbitration or ACK errors, then on transfer-over interrupts advances the state: for reads it collects the previous RX byte and issues another read command with or without ACK; for writes it pushes the next TX byte. At the end it either sends STOP or completes immediately, then disables IRQs and completes the wait.

## Dependencies

Kconfig exposes `CONFIG_I2C_HIX5HD2`, dependent on `ARCH_HISI`, `ARCH_HIX5HD2`, or `COMPILE_TEST`. The driver uses device tree compatible `"hisilicon,hix5hd2-i2c"`, platform MMIO/IRQ resources, clocks, completions, spinlocks, and runtime PM.

## Integration Points

The adapter is named `"hix5hd2-i2c"`, carries the OF node, and uses `i2c_add_adapter()`. Transfers call `pm_runtime_get_sync()` and `pm_runtime_put_autosuspend()` around the message array, making power state part of every user-visible transaction.

## Risks

The driver comment says only 7-bit addresses are supported, and functionality excludes SMBus quick. Timeout or bus-idle failures reset the controller by cycling the clock, which can disrupt concurrent expectations if callers retry aggressively. The SCL divider formula assumes a valid parent clock and requested rate. Error handling depends on interrupt bits arriving in expected order; missed interrupts lead to timeout and reset.

## Test and Build Signals

Build with `CONFIG_I2C_HIX5HD2`. Runtime checks include adapter registration from OF, standard and fast clock-frequency values, read and write transfers, multi-message stop and repeated-start decisions, runtime suspend/resume cycles, arbitration loss returning `-EAGAIN`, NACK returning `-ENXIO`, and timeout reset behavior. Build also validates `pm_ptr()` coverage for runtime PM ops.
