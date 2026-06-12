# Research: sources/linux/drivers/i2c/busses/i2c-at91.h

## Purpose
This header defines the shared register map, bit fields, constants, state structures, and cross-file prototypes for the AT91 TWI I2C driver split across core, master, and slave files.

## Important APIs/Data Structures
- Register offsets and masks cover CR, MMR, SMR, IADR, CWGR, SR, interrupt registers, RHR/THR, alternative command, filters, FIFO, and version.
- `struct at91_twi_pdata` captures SoC feature variation.
- `struct at91_twi_dma` tracks DMA channels, scatterlist entries, direction, mapping, and in-progress state.
- `struct at91_twi_dev` is the central adapter/device state shared by all AT91 files.
- Prototypes expose shared MMIO, IRQ, bus init, master probe/init, and optional slave probe/init helpers.

## Control Flow
The header itself has no runtime flow, but it encodes the state that core probe fills and master/slave code consumes. If slave support is not built, inline stubs make slave init a no-op and slave probe return `-EINVAL`.

## Dependencies
Includes clock, completion, DMA mapping/engine, I2C, and platform-device kernel headers. It is tightly coupled to AT91 TWI hardware semantics and Linux I2C adapter/slave APIs.

## Integration Points
`i2c-at91-core.c` owns `struct at91_twi_dev` allocation and common helpers, while `i2c-at91-master.c` and `i2c-at91-slave.c` use the same fields for mutually exclusive roles. Feature flags in `at91_twi_pdata` control logic in master clocking, filtering, alt-command, FIFO, and recovery code.

## Risks
Register bit definitions are shared assumptions; an incorrect mask can corrupt all roles. Conditional slave fields mean code must stay inside the matching config guard. `AT91_TWI_INT_MASK` intentionally covers both master and slave bits, so shared interrupt masking must account for role-specific behavior.

## Test/Build Signals
Compile both with and without `CONFIG_I2C_AT91_SLAVE_EXPERIMENTAL`. Warnings about unused prototypes or missing guarded fields indicate integration drift. Hardware tests should indirectly validate register definitions through successful probe, transfer, DMA, FIFO, filter, and slave paths.
