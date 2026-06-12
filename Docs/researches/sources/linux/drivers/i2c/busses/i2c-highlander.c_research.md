# Research: sources/linux/drivers/i2c/busses/i2c-highlander.c

## Purpose

`i2c-highlander.c` implements the Renesas Highlander FPGA SMBus adapter for R0P7780LC0011RL and R0P7785LC0011RL boards. It is not a full I2C master driver; it advertises and implements selected SMBus byte-data and I2C-block-style operations supported by the FPGA register interface.

## Important APIs and Data Structures

- `struct highlander_i2c_dev` stores the mapped FPGA register base, adapter, IRQ/completion state, last-read delay bookkeeping, and the current transfer buffer.
- `highlander_i2c_algo` exposes `.smbus_xfer = highlander_i2c_smbus_xfer` and a functionality mask limited to `I2C_FUNC_SMBUS_BYTE_DATA` and `I2C_FUNC_SMBUS_I2C_BLOCK`.
- Module parameters `iic_force_poll`, `iic_force_normal`, `iic_timeout`, and `iic_read_delay` control interrupt use, speed mode, timeout, and board-specific read pacing.
- `smbus_write_data()` and `smbus_read_data()` translate byte buffers to the FPGA's 16-bit big-endian data register layout.

## Control Flow

Probe maps the memory resource manually, optionally requests an IRQ, enables or disables FPGA interrupts, configures speed/mode, resets the adapter, and registers a numbered adapter. Transfers initialize completion, validate SMBus operation type and block length, program transfer-size mode bits, clear stale completion status, write target address and command bytes, then call read or write helpers. The read path starts the controller, waits for completion, optionally enforces an inter-read delay, and copies up to 32 bytes from 16-bit registers. The write path preloads data registers, waits for bus availability, starts the operation, and waits for completion.

## Dependencies

Kconfig exposes `CONFIG_I2C_HIGHLANDER`, dependent on `SH_HIGHLANDER` or `COMPILE_TEST`. The driver uses platform devices, raw MMIO, completions, IRQs, Linux SMBus adapter APIs, and module parameters.

## Integration Points

The platform driver name is `"i2c-highlander"`, with adapter name `"HL FPGA I2C adapter"` and numbered bus ID from `pdev->id`. It sets `I2C_CLASS_HWMON`, so hardware-monitoring clients can be auto-detected by legacy mechanisms.

## Risks

The driver supports only fixed SMBus sizes of 1, 8, 16, or 32 bytes; unsupported sizes fail early. Polling mode busy-loops with `cond_resched()`, so bad hardware can burn CPU until timeout. Some boards need large read delays to avoid corrupted data, making timing a platform-specific risk. Manual resource management means all probe failure paths must release IRQs, mappings, and allocations correctly.

## Test and Build Signals

Build with `CONFIG_I2C_HIGHLANDER`. Runtime checks include successful reset, adapter registration, interrupt and forced-poll modes, supported block sizes, ACK abnormality recovery, and board-specific read-delay tuning. Negative tests should cover unsupported command sizes, unsupported transfer lengths, timeout waiting for BBSY, and missing IRQ fallback to polling.
