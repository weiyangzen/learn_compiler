# Research: sources/linux/drivers/net/ethernet/sfc/efx_channels.h

## Purpose
Declares the channel, interrupt, event queue, NAPI, and queue-stat interfaces used across the SFC driver.

## Important APIs/Data Structures
- Interrupt lifecycle declarations include probe/remove, soft enable/disable, hard enable/disable, and affinity helpers.
- Event queue declarations cover probe/init/start/stop/fini/remove.
- Channel lifecycle declarations cover init/probe/set/realloc/start/stop/fini/remove/copy.
- `efx_get_queue_stat_rx_hw_drops()` returns per-channel RX hardware drops when supported.
- NAPI init/fini helpers are declared for per-channel and whole-NIC setup.

## Control Flow
The only inline logic is `efx_get_queue_stat_rx_hw_drops()`, which calls the NIC-type counter hook when present and returns zero otherwise. Other control flow is implemented in `efx_channels.c`.

## Dependencies
- Includes `net_driver.h` for `struct efx_nic`, `struct efx_channel`, and queue types.
- Implementations depend on NIC callbacks and common RX/TX queue helpers.

## Integration Points
- Used by `efx.c`, `efx_common.c`, and `ethtool.c` for probe, open/stop, reset, and ring resize operations.
- Queue stats feed netdev statistic callbacks.

## Risks
- Channel lifecycle declarations encode ordering expectations shared by many files; signature changes have broad impact.
- The inline drop-stat helper silently returns zero when no NIC hook exists, so consumers must treat absence of support distinctly from a real zero only when needed.

## Test/Build Signals
- Build success confirms API consistency with implementation.
- Runtime channel probe/open/stop and ethtool ring operations exercise most declarations.
