# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10-i2c.c

## Purpose
This file implements the SOLO6x10 hardware I2C master adapter used by on-board devices such as Techwell video/audio decoders and the SAA7128 encoder. It registers two Linux I2C adapters over the shared SOLO IIC engine and drives transfers through a small interrupt-driven state machine.

## Important APIs and Data Structures
`solo_i2c_readbyte()` and `solo_i2c_writebyte()` are convenience helpers for register-style I2C devices. They build `struct i2c_msg` arrays and call `i2c_transfer()` on `solo_dev->i2c_adap[id]`.

The transfer engine state lives in `struct solo_dev`: `i2c_state`, `i2c_mutex`, `i2c_id`, `i2c_wait`, `i2c_msg`, `i2c_msg_num`, and `i2c_msg_ptr`.

`solo_i2c_algo` exposes `.master_xfer = solo_i2c_master_xfer` and `.functionality = solo_i2c_functionality`, advertising `I2C_FUNC_I2C`.

## Control Flow
`solo_i2c_init()` enables the hardware with `SOLO_IIC_PRESCALE(8) | SOLO_IIC_ENABLE`, initializes synchronization state, and registers `SOLO_I2C_ADAPTERS` adapters.

`solo_i2c_master_xfer()` locates the adapter index, locks `i2c_mutex`, stores the active message array in `solo_dev`, clears `SOLO_IIC_CTRL`, enables `SOLO_IRQ_IIC`, and starts the first message. It then waits up to `HZ / 2` for `i2c_state` to become `IIC_STATE_STOP`, or exits early on signal/timeout.

`solo_i2c_isr()` reads `SOLO_IIC_CTRL`, aborts on transfer/signal error or invalid adapter id, and dispatches by state. Start transitions into read or write. Write pushes bytes through `SOLO_IIC_TXD`; read consumes bytes from `SOLO_IIC_RXD`. Message completion advances to the next message, optionally issuing repeated starts unless `I2C_M_NOSTART` is set. `solo_i2c_stop()` disables the interrupt and wakes the waiter.

## Dependencies
This file depends on Linux I2C core APIs, wait queues, signal handling, SOLO IIC register macros from `solo6x10-regs.h`, and IRQ helpers from `solo6x10.h`.

## Integration Points
Techwell setup and controls use adapter `SOLO_I2C_TW`; SAA7128 setup uses `SOLO_I2C_SAA`. The interrupt handler must call `solo_i2c_isr()` for `SOLO_IRQ_IIC`. All higher-level board I2C traffic serializes through the single `i2c_mutex` because the hardware can handle only one I2C event at a time.

## Risks
The file contains an explicit warning that the current ISR does too much work and does not fully use status-register arbitration. `solo_i2c_readbyte()` does not validate the return value from `i2c_transfer()`, so it can return uninitialized or stale `data` on failure. `solo_i2c_master_xfer()` returns `num - i2c_msg_num`, which can report partial success on timeout or signal without a detailed errno. The `I2C_M_NOSTART` cases stop rather than supporting every possible combined-message pattern.

## Test and Build Signals
Build coverage requires I2C core and SOLO register definitions. Runtime signals include successful adapter registration, Techwell chip detection over adapter 0, SAA7128 writes over adapter 1, I2C IRQs waking blocked transfers, and clean adapter removal in `solo_i2c_exit()`. Timeout counters are not local here, so I2C failures usually surface as missing decoder/frontend setup.
