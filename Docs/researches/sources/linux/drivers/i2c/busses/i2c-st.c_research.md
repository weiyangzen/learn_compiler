# Research: sources/linux/drivers/i2c/busses/i2c-st.c

## Purpose
This driver exposes STMicroelectronics SSC-based I2C controllers as Linux I2C adapters. The SSC block is configured into I2C master mode, supports standard and fast mode timing, performs interrupt-driven FIFO transfers, and provides a controller-specific bus recovery method that temporarily uses the dual-role SSC/SPI behavior to emit clock pulses.

## Important APIs and Data Structures
`struct st_i2c_dev` stores the adapter, device, MMIO base, IRQ, SSC clock, mode, deglitch pulse widths, completion, busy flag, and active `struct st_i2c_client`. `struct st_i2c_client` stores the 8-bit address, remaining count, bytes clocked for reads, buffer, result, and whether this message should end with STOP. `struct st_i2c_timings` stores standard/fast timing requirements used by `st_i2c_hw_config`.

The exported Linux-facing pieces are `st_i2c_algo`, `st_i2c_recovery_info`, `st_i2c_probe`, and `st_i2c_remove`. OF properties include `clock-frequency`, `st,i2c-min-scl-pulse-width-us`, and `st,i2c-min-sda-pulse-width-us`.

## Control Flow
Probe maps the SSC registers, parses the IRQ and `ssc` clock, chooses standard or fast mode, requests a threaded IRQ, selects pinctrl default/idle states, reads deglitch settings, initializes the adapter, and calls `i2c_add_adapter`.

`st_i2c_xfer` marks the controller busy, enables the clock, selects default pinctrl, programs the hardware, then calls `st_i2c_xfer_msg` for each message. Each message enables the SSC master/FIFO path, writes the target address into TX FIFO, optionally pre-fills write data, enables NACK/TX-empty/arbitration interrupts, starts the transfer for the first message, and waits for completion. The interrupt thread examines enabled status bits, handles TX-empty for writes, clocks reads by writing dummy bytes, reads RX FIFO contents, emits STOP or repeated START, and reports NACK as `-EIO` and arbitration loss as `-EAGAIN`.

## Dependencies
The driver depends on the Linux I2C core, platform/OF APIs, pinctrl PM states, clock framework, threaded IRQs, and relaxed MMIO access. It matches `st,comms-ssc-i2c` and `st,comms-ssc4-i2c`.

## Integration Points
The adapter advertises `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL` and uses `i2c_recover_bus` through `st_i2c_recovery_info`. System sleep refuses suspend while `busy` is true and otherwise moves pinctrl to sleep/default/idle states. The recovery path is an integration point with the I2C core when bus busy is detected before a transfer.

## Risks
The interrupt handler chooses one status bit via `__fls(sta & ien)`, so status priority depends on bit positions. Read mode relies on synthetic TX FIFO bytes to generate SCL clocks and on careful ACK disable before the final byte. Bus recovery reconfigures the IP away from I2C mode, which is effective only for this SSC design and can surprise maintainers expecting GPIO recovery. Deglitch properties treat malformed values as fatal while missing values are tolerated only according to `of_property_read_u32` return semantics.

## Test and Build Signals
Build signals are successful compilation with platform, OF, pinctrl, clock, and I2C support. Runtime tests should cover standard and fast mode, write/read/mixed-message transfers, repeated-start without STOP, NACK and arbitration-lost paths, pinctrl transitions, busy-bus recovery, and suspend attempts during and after active transfers.
