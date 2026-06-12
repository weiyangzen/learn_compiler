# Research: sources/linux/drivers/i2c/busses/i2c-npcm7xx.c

## Purpose
`i2c-npcm7xx.c` is the Nuvoton NPCM7xx/NPCM8xx I2C/SMBus platform driver. It supports master transfers, optional I2C slave mode, FIFO acceleration, PEC/read-block handling, bus recovery, timing table programming, and debug counters for common bus fault conditions.

## Important APIs/Data Structures
`struct npcm_i2c` is the central state object. It contains the `i2c_adapter`, MMIO base, variant data, spinlock, transfer completion, active message pointers, APB clock, recovery info, master/slave state machines, read/write buffers and indices, FIFO/PEC/read-block flags, bus frequency, optional slave buffers, and counters for bus error, recovery, NACK, timeout, and completed transfers. `struct npcm_i2c_data` captures FIFO size and bit masks that differ between NPCM7xx and NPCM8xx.

Important APIs are `npcm_i2c_master_xfer()`, `npcm_i2c_bus_irq()`, `npcm_i2c_int_master_handler()`, optional `npcm_i2c_reg_slave()`/`npcm_i2c_unreg_slave()`, `npcm_i2c_recovery_tgclk()`, `npcm_i2c_init_clk()`, `npcm_i2c_init_module()`, and `npcm_i2c_probe_bus()`. The adapter algorithm advertises I2C, SMBus emulation, block data, PEC, and slave functionality.

## Control Flow
Probe allocates the bus object, reads OF match data, obtains the I2C alias number, samples the APB clock, configures the global segment control register through syscon/regmap, maps MMIO, requests the IRQ, initializes module timing from `clock-frequency`, installs recovery callbacks, registers a numbered adapter, and creates debugfs counters.

Master transfer setup converts one-message reads/writes or two-message write-then-read operations into internal `nwrite`/`nread` buffers. It waits for bus free, temporarily disables slave address matching when needed, stores the destination address for recovery, resets/recovers on bus busy or prior BER state, initializes completion state, enables interrupts, and starts the transaction with a stalled start. IRQ handling dispatches between master and optional slave mode; master IRQ processing handles NACK, bus error, end-of-busy, stalled-start, SDA/FIFO events, FIFO refill/drain, and completion callback. Timeouts trigger bus recovery and state reset.

## Dependencies
The driver depends on platform devices with OF match data, clocks, regmap/syscon for Nuvoton global control, debugfs, the I2C core, optional `CONFIG_I2C_SLAVE`, completions, spinlocks, and MMIO accessors. Timing is table driven for 100 kHz, 400 kHz, and 1 MHz operation.

## Integration Points
Device-tree compatibles are `nuvoton,npcm750-i2c` and `nuvoton,npcm845-i2c`; `clock-frequency` selects timing, and `nuvoton,sys-mgr` or the fallback compatible locates global control. The driver registers a numbered adapter using OF alias data and exposes bus recovery via `i2c_bus_recovery_info`. Optional slave mode integrates through `i2c_slave_event()`. Debugfs files under the adapter expose fault and completion counters.

## Risks
The file contains several coupled state machines: master, slave, FIFO, PEC, block read, and recovery. Incorrect bank selection or FIFO status masks can corrupt transfers, especially across NPCM7xx/NPCM8xx differences. Slave and master modes share the same IRQ and registers, so address re-enable and locking order are important. Recovery depends on TGCLK toggling and the stored destination address; stale state could make recovery incomplete. Long adapter timeout values are intentional for multi-master systems and should not be shortened casually.

## Test/Build Signals
Build with platform, OF, regmap, debugfs, and both `CONFIG_I2C_SLAVE` enabled and disabled to cover conditional code. Runtime signals include successful numbered adapter registration, debugfs counter creation, clean transfers at 100 kHz/400 kHz/1 MHz, write-then-read combined messages, SMBus block/PEC reads, slave callbacks, injected NACK/BER/timeouts, and successful `i2c_recover_bus()` through the TGCLK path.
