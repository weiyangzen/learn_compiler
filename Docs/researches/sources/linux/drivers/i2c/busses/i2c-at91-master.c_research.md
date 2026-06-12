# Research: sources/linux/drivers/i2c/busses/i2c-at91-master.c

## Purpose
This file implements master-mode transfers for AT91 TWI controllers, including clock/filter programming, interrupt-driven PIO transfers, optional DMA/FIFO handling, alternative command mode, SMBus block reads, and bus recovery.

## Important APIs/Data Structures
- `at91_init_twi_bus_master()` enables FIFO/master mode, disables slave mode, writes CWGR, and configures digital/analog filters.
- `at91_calc_twi_clock()` computes CWGR divider/hold/filter values from firmware I2C timings and controller pdata.
- DMA helpers configure, start, and clean up RX/TX transfers through `struct at91_twi_dma`.
- `atmel_twi_interrupt()` handles RXRDY, TXRDY, TXCOMP, NACK, and error status collection.
- `at91_twi_xfer()` is the I2C core transfer entry point. `at91_twi_quirks` permits a limited write-then-read combined transfer via internal address registers.

## Control Flow
Probe initializes completions, requests the IRQ, tries DMA for OF devices, reads FIFO/filter properties, calculates timing, configures recovery, and installs the master algorithm. A transfer optionally converts two-message write/read sequences into internal-address mode, enables alt-command mode for supported bounded-length transfers, programs MMR/IADR, obtains a DMA-safe buffer if needed, and calls `at91_do_twi_transfer()`. That routine resets completion/status, clears pending interrupts/FIFOs, starts quick/read/write operations, waits for completion, maps status bits to errno, cleans up DMA on error, clears lock/FIFO state, and invokes I2C bus recovery.

## Dependencies
Uses the I2C core, DMA engine, Linux completions, runtime PM, GPIO/pinctrl recovery, firmware timing parser, and shared AT91 register definitions from `i2c-at91.h`.

## Integration Points
The algorithm is attached by the core AT91 probe and exposed through `i2c_adapter`. Device tree properties such as `atmel,fifo-size`, `i2c-digital-filter`, and `i2c-analog-filter` shape hardware setup. DMA channels named `tx` and `rx` are optional. Recovery integrates either controller CLEAR command or generic pinctrl/GPIO recovery through `adapter.bus_recovery_info`.

## Risks
The IRQ/DMA path has several race-sensitive sections around NACK, TXCOMP, LOCK, and STOP generation. Reads without alt-command mode intentionally leave the last bytes to PIO to avoid late STOP and extra data. SMBus block length validation can abort mid-read. Combined transfer support is narrow: max first message length is 3, write must come first, and addresses must match. DMA cleanup must not unmap or terminate stale state twice.

## Test/Build Signals
Build with DMA, FIFO-capable SoC data, and non-DMA fallbacks. Runtime tests should cover simple reads/writes, zero-length quick transfers, write-then-read register access, SMBus block reads, NACK handling, bus recovery on held SDA, suspend/resume reinitialization, and operation with/without alternative command mode.
