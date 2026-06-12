# Research: sources/linux/drivers/i2c/busses/i2c-stm32f7.c

## Purpose
This driver implements STM32F7/STM32MP I2C controllers as full-featured Linux I2C adapters. It supports master transfers, atomic polling transfers, SMBus protocols with PEC, optional DMA, slave mode, SMBus host notify and alert, Fast Mode Plus configuration, runtime PM, wakeup, and register backup/restore across system sleep.

## Important APIs and Data Structures
`struct stm32f7_i2c_dev` is the main controller state: adapter, device, MMIO base, clock, completion, message sequence state, F7-specific message state, timing setup/output, up to three slave clients, DMA helper, Fast Mode Plus syscon data, wakeup and SMBus flags, filter settings, alert data, and atomic-transfer state. `struct stm32f7_i2c_setup`, `struct stm32f7_i2c_spec`, and `struct stm32f7_i2c_timings` model timing inputs, I2C spec limits, and computed TIMINGR fields. `struct stm32f7_i2c_msg` adds SMBus-specific fields and an aligned SMBus buffer.

The Linux algorithm `stm32f7_i2c_algo` provides `.xfer`, `.xfer_atomic`, `.smbus_xfer`, `.functionality`, `.reg_slave`, and `.unreg_slave`. It uses shared DMA helpers from `i2c-stm32.c`.

## Control Flow
Probe selects SoC setup data from OF match, maps registers, gets IRQs, parses wakeup, enables clock, resets the block, requests event and optional error IRQs, computes timing from firmware timing properties and filter settings, enables Fast Mode Plus when needed, initializes optional DMA, configures wake IRQ, enables runtime PM, programs hardware, registers the adapter, and optionally enables SMBus host-notify and SMBus alert.

Timing computation enumerates valid prescaler/SCLDEL/SDADEL candidates, then searches SCL low/high values that satisfy I2C spec limits and minimize clock error. If timing fails above standard mode, setup downgrades to the next lower supported bus rate.

Master transfers enter through `stm32f7_i2c_xfer_core`. The driver resumes runtime PM, waits for a free bus, initializes message sequence state, configures CR2 address/direction/NBYTES/reload and CR1 interrupts or DMA, emits START, and waits either through completions or atomic polling. The event ISR handles TXIS/RXNE in hard IRQ, wakes the thread for NACK/STOP/TC/TCR, reloads chunks beyond 255 bytes, chains repeated-start messages, waits for DMA completion before STOP/next message, and completes on STOP. Error handling clears BERR/ARLO/PEC/ALERT, releases the bus when needed, terminates DMA, and completes.

SMBus transfer setup builds protocol-specific command/data buffers, handles repeated-start reads, block read reload after the count byte, optional PEC byte generation/checking, and returns data to `union i2c_smbus_data`. Slave mode programs OAR1/OAR2 or SMBus host address, handles address match, byte callbacks through `i2c_slave_event`, STOP/NACK, and wakeup control.

## Dependencies
The driver depends on platform/OF, reset, clocks, pinctrl, runtime PM, wake IRQ, I2C and SMBus core, DMAengine through `i2c-stm32.h`, regmap/syscon for some Fast Mode Plus controls, and MMIO/interrupt APIs. OF compatibles are `st,stm32f7-i2c`, `st,stm32mp15-i2c`, `st,stm32mp13-i2c`, and `st,stm32mp25-i2c`.

## Integration Points
It integrates deeply with the I2C core as master, SMBus, and slave adapter; with SMBus alert/host-notify helper clients; with runtime/system PM; with optional DMA channels named `tx` and `rx`; and with syscon Fast Mode Plus bits or a CR1 FMP bit depending on SoC setup. It advertises I2C, 10-bit, slave, many SMBus operations, PEC, I2C block, and host notify when SMBus mode is enabled.

## Risks
This is a high-complexity state machine. Risks include subtle races between hard IRQ, threaded IRQ, DMA callback, and timeout/error cleanup; timing-search errors when rise/fall/filter properties are unusual; bus speed silently downgraded after timing failure; differences between single-IRQ and separate event/error IRQ SoCs; and slave registration constraints across host-notify, 7/10-bit OAR1, and 7-bit-only OAR2 slots. DMA is optional and must be disabled/unmapped exactly once on every completion/error path. SMBus block read and PEC handling depend on buffer indexing and count-byte semantics.

## Test and Build Signals
Build coverage should include DMA, SMBus, PM, syscon/regmap, and slave-mode configurations. Runtime testing should cover master IRQ PIO and DMA transfers, atomic transfers, >255-byte reloads, repeated starts, 7-bit and 10-bit addressing, all advertised SMBus commands including PEC/block process call, SMBus alert and host notify, slave RX/TX callbacks, wakeup-source behavior, suspend/resume register restore, Fast Mode Plus enable/disable, NACK/ARLO/BERR/PEC error paths, and fallback when DMA channels are absent.
