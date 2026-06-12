# Research: sources/linux/drivers/i2c/busses/i2c-sh_mobile.c

## Purpose
This file implements the SuperH Mobile and Renesas R-Mobile/R-Car IIC adapter. It supports interrupt-driven and atomic transfers, runtime PM, optional DMA, SoC-specific timing setup, and an R8A7740 pad-reset workaround.

## Important APIs/Data Structures
`struct sh_mobile_i2c_data` stores device/MMIO/adapter state, clock and timing registers, interrupt mask flags, lock/wait queue, active message position/status, STOP and DMA state, resource/DMA channels, and DMA buffer. `enum sh_mobile_i2c_op` describes primitive controller operations. `struct sh_mobile_dt_config` supplies timing setup callbacks and clock-count divisors. `sh_mobile_i2c_algorithm` exposes `.xfer`, `.xfer_atomic`, and protocol-mangling functionality.

## Control Flow
Probe gets the clock, hooks all IRQ resources, maps registers, reads bus speed, detects extended timing bits, enables runtime PM for setup, initializes timing with variant data, initializes DMA placeholders, configures adapter fields, and registers a numbered adapter. `sh_mobile_xfer()` resumes the device, iterates messages, starts the channel, triggers START as needed, then waits through IRQs or atomic polling. The ISR records status, starts DMA after address preface, handles arbitration/NACK flags, advances read/write state, clears WAIT, and wakes on software completion. After each message the transfer path polls busy or DTE depending on STOP/repeated-start behavior.

## Dependencies
The driver uses platform/OF matching, clocks, runtime PM, MMIO accessors, IRQs, spinlocks, wait queues, DMA engine APIs, I2C DMA-safe buffer helpers, and adapter suspend/resume marking.

## Integration Points
OF compatibles select default, fast-clock, or R8A7740 workaround setup. Multiple IRQ resources may be requested. The adapter registers with `i2c_add_numbered_adapter()`, rejects zero-length reads, and advertises SMBus emulation plus protocol mangling. DMA channels are requested lazily by `"tx"` and `"rx"`.

## Risks
The transfer state machine depends on precise interrupt order documented in the file header. Read transfers require two position offsets for address-to-data switching. DMA completion simulates the PIO end condition and must coordinate with STOP generation. Atomic transfer bypasses IRQ wakeups and polls status. Timing register range differs by hardware with optional bit 8 stored in ICIC. Runtime PM wraps every transfer, so PM failures can break all I/O.

## Test/Build Signals
Build registration uses `subsys_initcall(sh_mobile_i2c_adap_init)` and an OF device table. Probe logs adapter number and bus speed. Tests should cover write/read lengths from zero/one to multi-byte, repeated-start without STOP, `I2C_M_STOP`, atomic transfers, DMA success/fallback/timeout cleanup, arbitration loss `-EAGAIN`, NACK `-ENXIO`, timing range rejection, R8A7740 workaround setup, and suspend/resume marking.
