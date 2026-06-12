# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-spi.h

## Purpose
`cvmx-spi.h` defines the public control contract for Octeon SPI4 interfaces: mode selection, interface bring-up/restart entry points, and the callback table used to customize each stage of initialization.

## Important APIs/data structures
- `cvmx_spi_mode_t` encodes unknown, TX half-duplex, RX half-duplex, and full duplex operation.
- `cvmx_spi_callbacks_t` bundles six hooks: reset, calendar setup, clock detect, training, calendar sync, and interface-up.
- `cvmx_spi_is_spi_interface()` checks `CVMX_GMXX_INF_MODE(interface)` bits to determine whether GMX is configured for SPI.
- `cvmx_spi_start_interface()` and `cvmx_spi_restart_interface()` are the main external orchestration APIs.
- `cvmx_spi_get_callbacks()` and `cvmx_spi_set_callbacks()` manage the active callback set.
- `cvmx_spi4000_*()` helpers are stubs in this header and currently return neutral values.

## Control flow
- The intended startup sequence is encoded by the callback table ordering: reset, calendar setup, clock detection, link training, calendar synchronization, then interface-up handling.
- `cvmx_spi_is_spi_interface()` is the only inline logic here and simply reads a GMX mode CSR.
- SPI4000-related helpers do not perform real work in this header; they are placeholders that always report "not present" or return zeroed data.

## Dependencies
- Includes `cvmx-gmxx-defs.h` for `CVMX_GMXX_INF_MODE` and the inbound-status union used by `cvmx_spi4000_check_speed()`.
- Runtime implementations rely on `cvmx_read_csr()` from the wider CVMX environment.

## Integration points
- Board or interface code calls `cvmx_spi_start_interface()` to bring up packet interfaces configured in SPI mode.
- Alternative platform-specific sequencing plugs in through the callback table rather than editing the core API surface.
- Any SPI4000 support would layer on top of these hooks, though the header’s built-in helpers are effectively disabled.

## Risks
- The real behavior is in external implementations, so the callback contract is the key compatibility point; missing or mismatched callbacks can break bring-up.
- `cvmx_spi_is_spi_interface()` only reflects CSR configuration, not successful electrical link state.
- The SPI4000 helpers can mislead readers because they exist but are no-ops.

## Test/build signals
- This header contributes ABI and inline probe logic; actual validation depends on the external `cvmx_spi_*` implementations and hardware link training.
- No SPI build/test path was run during this task.
