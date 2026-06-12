# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-stxx-defs.h

## Purpose
`cvmx-stxx-defs.h` defines the STXx transmit-side SPI4 CSR block, including arbitration, interrupt status, calendar programming, burst sizing, statistics, and DIP/backpressure counters.

## Important APIs/data structures
- Address macros cover control (`COM_CTL`, `ARB_CTL`, `MIN_BST`), interrupts (`INT_MSK`, `INT_REG`, `INT_SYNC`), statistics (`STAT_*`), and SPI4 framing/calendar (`SPI4_CALX`, `SPI4_DAT`, `SPI4_STAT`).
- `__cvmx_interrupt_stxx_int_msk_enable()` is declared externally for interrupt integration.
- Representative unions:
  - `cvmx_stxx_com_ctl` for interface enable.
  - `cvmx_stxx_arb_ctl` for transmit arbitration flags.
  - `cvmx_stxx_int_*` for calendar parity, burst overrun, data overrun, sync, and frame errors.
  - `cvmx_stxx_stat_*` and counter unions for byte/packet accounting.

## Control flow
- The header is declarative. Normal use is to program `COM_CTL`, arbitration, min-burst, and calendar/data registers, then monitor `INT_REG`/`SPI4_STAT` and statistics counters during operation.
- Counter management is explicit through `STAT_CTL.clr`.

## Dependencies
- Requires `CVMX_ADD_IO_SEG()` and shared integer/endian definitions.

## Integration points
- Consumed alongside `cvmx-srxx-defs.h` by SPI4 driver or bring-up code.
- Interrupt code uses `INT_MSK` and `INT_SYNC`, while performance monitoring reads the stats and backpressure counters.

## Risks
- Transmit-side calendar and burst settings must match the remote endpoint and receive-side configuration.
- Clearing statistics is destructive, so diagnostic code must serialize access if counters are shared.
- Interrupt causes such as `nosync`, `diperr`, and `datovr` require transport-specific recovery outside this header.

## Test/build signals
- Header-only typed CSR definitions.
- No SPI4 TX hardware validation or kernel build was run during this task.
