# Research: sources/linux/drivers/i2c/busses/i2c-img-scb.c

## Purpose

`i2c-img-scb.c` drives the Imagination Technologies Serial Control Bus I2C IP. It supports several controller modes: raw line override for recovery-like operations, atomic command sequencing, automatic FIFO-driven transfers, fixed command sequences for reset/stop, and wait-for-stop handling to safely finish transfers before clocks are disabled.

## Important APIs and Data Structures

- `struct img_i2c` stores adapter state, MMIO base, `sys` and `scb` clocks, bitrate, mode, interrupt mask, line status, completion, lock, current copied `i2c_msg`, timer state, atomic command state, and sequence pointer.
- `enum img_i2c_mode` drives mode-specific interrupt masks through `img_i2c_int_enable_by_mode`.
- `struct img_i2c_timings` defines standard and fast-mode timing requirements.
- `img_i2c_algo` exposes `.xfer = img_i2c_xfer` and SMBus emulation functionality.
- `img_i2c_reset_seq` and `img_i2c_stop_seq` provide fixed atomic command streams.

## Control Flow

Probe maps registers, gets IRQ and both clocks, requests the IRQ, initializes the exception timer, reads `clock-frequency`, fills the adapter, enables runtime PM, initializes hardware timing and reset sequence, and registers a numbered adapter.

Transfers reject zero-length reads, choose atomic mode if any message is zero-length write or uses `I2C_M_IGNORE_NAK`, resume the device, then process each message with a copied message structure. Automatic mode programs read/write address and count registers, manages FIFO watermarks in the ISR, and uses transaction halt to preserve repeated starts. Atomic mode emits low-level commands and advances through start, address/data, ACK/NACK, read data, and stop states based on latched line-status bits. A timer periodically enables slave-event interrupts if an abort condition is seen in automatic mode.

The ISR clears interrupt and line-status bits, handles fatal SCLK-low timeout, dispatches by current mode, transitions to wait-stop when necessary, completes only after register access is done, and updates the interrupt mask.

## Dependencies

Kconfig exposes `CONFIG_I2C_IMG`, dependent on `MIPS` or `COMPILE_TEST`. The driver uses OF compatible `"img,scb-i2c"`, platform MMIO/IRQ resources, clocks, timers, completions, spinlocks, runtime PM, and Linux I2C core APIs.

## Integration Points

The adapter is named `"IMG SCB I2C"` and uses the platform device ID as adapter number. Firmware provides `clock-frequency` and clock resources named `"sys"` and `"scb"`. Runtime PM gates both clocks between transactions, and system sleep forces suspend/resume through PM helpers.

## Risks

The mode machine is complex and sensitive to interrupt ordering, latched line-status clearing, and transaction halt behavior. Automatic mode intentionally avoids some interrupts and relies on a timer to detect abort conditions. Clock and timing calculations clamp unsupported high bitrates but still depend on sane clock rates. Fatal mode persists after clock-low timeout and rejects later transfers. Zero-length reads are rejected by design.

## Test and Build Signals

Build with `CONFIG_I2C_IMG`. Runtime tests should cover adapter registration, standard and fast timing, automatic read/write transfers, repeated-start multi-message transfers, zero-length write probing through atomic mode, `I2C_M_IGNORE_NAK`, abort/stop recovery, timeout handling, runtime suspend/resume, and system sleep resume reinitialization. IRQ tracing should confirm stop detection before autosuspend.
