# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-srxx-defs.h

## Purpose
`cvmx-srxx-defs.h` defines the SRXx receive-side SPI4 register block used for interface enablement, calendar entries, packet status, and software tick injection.

## Important APIs/data structures
- Address macros: `CVMX_SRXX_COM_CTL`, `IGN_RX_FULL`, `SPI4_CALX()`, `SPI4_STAT`, `SW_TICK_CTL`, and `SW_TICK_DAT`.
- `cvmx_srxx_com_ctl` exposes interface enable, status-enable, and port-count fields.
- `cvmx_srxx_ign_rx_full` controls ignoring RX-full conditions on a per-port mask.
- `cvmx_srxx_spi4_calx` defines per-entry port calendars plus parity.
- `cvmx_srxx_spi4_stat` exposes frame length and `m` status fields.
- `cvmx_srxx_sw_tick_ctl/dat` model a software-generated tick or packet-fragment injection path.

## Control flow
- No inline logic is present; the consuming code programs the receive interface by setting `COM_CTL`, loading calendar entries, and optionally using `SW_TICK_*` to push test/control data.
- Runtime monitoring reads `SPI4_STAT` and potentially adjusts `IGN_RX_FULL` behavior.

## Dependencies
- Requires `CVMX_ADD_IO_SEG()` and common integer/endian definitions.

## Integration points
- Used by SPI4 bring-up code together with transmit-side `cvmx-stxx-defs.h` and common orchestration in `cvmx-spi.h`.
- `SW_TICK_*` suggests use in test, diagnostics, or controlled data injection paths.

## Risks
- Calendar and port-count programming must match the actual interface topology; mismatches can route traffic incorrectly.
- `IGN_RX_FULL` can hide backpressure/full conditions, so enabling it carelessly may mask real congestion issues.

## Test/build signals
- Header-only register definitions with no built-in validation.
- Real verification would require SPI4 configuration code and hardware observation; none was run here.
