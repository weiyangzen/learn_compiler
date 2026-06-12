# Research: sources/linux/drivers/i2c/busses/i2c-axxia.c

## Purpose
This file implements master and slave support for the LSI Axxia API2C controller, including FIFO servicing, sequence-mode write-then-read transfers, bus recovery, 10-bit addressing, and SMBus block reads.

## Important APIs/Data Structures
- `struct axxia_i2c_dev` stores MMIO base, current messages, transfer counters, completion, clock, adapter, slave client, and IRQ.
- `axxia_i2c_init()` resets the controller and programs SCL timing, setup/hold times, spike filter, and wait timer.
- `axxia_i2c_isr()` dispatches master and slave interrupt handling.
- `axxia_i2c_xfer_seq()` handles optimized two-message write/read sequences.
- `axxia_i2c_xfer_msg()` handles normal manual/automatic single-message transfers.
- `axxia_i2c_reg_slave()` / `unreg_slave()` enable and disable slave mode.

## Control Flow
Probe maps resources, gets IRQ and `i2c` clock, reads `clock-frequency` with 100 kHz default, enables the clock, initializes hardware, requests IRQ, installs the algorithm, bus recovery info, and quirks, then adds the adapter. Master transfers either use sequence mode for one short write followed by one read to the same address, or iterate messages with manual mode for non-final messages and auto mode for the final message. IRQs fill TX FIFO, empty RX FIFO, complete on stop/sequence/manual done, and translate errors. Slave IRQs convert FIFO/status bits into I2C slave events.

## Dependencies
Uses OF platform binding `lsi,api2c`, clock framework, completions, IRQs, generic SCL recovery, and Linux I2C master/slave APIs.

## Integration Points
`adapter.bus_recovery_info` uses controller bus monitor bits to drive/read SCL/SDA. Adapter quirks cap reads/writes at 255 bytes. Slave mode shares the same IRQ and global control register with master mode.

## Risks
The controller has a documented 255-byte transfer limit. Sequence mode only accepts exact write-then-read shape and a first message length no larger than FIFO size. Timeout handling can reset hardware and recover the bus, so in-flight state must be cleared correctly. Slave and master interrupts share top-level status and must not starve each other.

## Test/Build Signals
Build with I2C slave support to cover all algorithm callbacks. Runtime tests should include standard/fast clock settings, 10-bit address transfers, long transfers rejected by quirks, sequence transfer success/NACK, SMBus block length validation, generic bus recovery, and slave read/write/stop callbacks.
