# Research: sources/linux/drivers/net/ethernet/sfc/ef100_rx.h

## Purpose
Declares the EF100 RX datapath entry points shared between EF100 NIC/event code and common SFC RX glue.

## Important APIs/Data Structures
- `ef100_rx_buf_hash_valid()` checks the EF100 RX-prefix hash-valid bit.
- `efx_ef100_ev_rx()` handles EF100 RX event queue completions.
- `ef100_rx_write()` posts RX descriptors to hardware.
- `__ef100_rx_packet()` completes the currently tracked RX packet on a channel.

## Control Flow
The header itself has no executable control flow. It exposes the functions used by channel/event processing and inline dispatch in other driver code.

## Dependencies
- Includes `net_driver.h` for `struct efx_channel`, `struct efx_rx_queue`, and kernel networking types.
- Paired with `ef100_rx.c`, which provides the concrete EF100 prefix and doorbell implementation.

## Integration Points
- Included by `efx.h`, allowing common RX helpers to dispatch to EF100-specific hash and packet routines.
- Used by EF100 NIC type operations and event handlers that need RX write or RX completion functions.

## Risks
- Prototype drift would break the indirect/common RX paths that include `efx.h`.
- Because this is a low-level hardware interface header, any signature change has broad impact across event, RX queue, and NIC type setup.

## Test/Build Signals
- Build success verifies that EF100 RX symbols match all call sites.
- RX event handling tests or boot-time NIC probe catch missing symbol linkage and function pointer wiring.
