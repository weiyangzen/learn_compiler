# Research: sources/linux/drivers/net/wireless/ath/wil6210/ethtool.c

## Purpose

`ethtool.c` wires a small ethtool surface for wil6210 netdevices, focused on interrupt coalescing. It lets users read and update RX/TX interrupt moderation timings while respecting runtime PM and monitor-mode limitations.

## Important APIs and Data Structures

- `wil_ethtoolops_get_coalesce()` fills `struct ethtool_coalesce` from hardware interrupt moderation registers.
- `wil_ethtoolops_set_coalesce()` validates requested coalescing fields and applies RX/TX usec values through `wil->txrx_ops.configure_interrupt_moderation()`.
- `wil_set_ethtoolops()` assigns the static `wil_ethtool_ops` table to a `struct net_device`.
- `wil_ethtool_ops` provides `.supported_coalesce_params`, `.get_coalesce`, and `.set_coalesce`.

## Control Flow

Get-coalesce takes a runtime PM reference, reads TX and RX ITR enable/count registers, converts enabled thresholds into `tx_coalesce_usecs` and `rx_coalesce_usecs`, and releases PM. Set-coalesce rejects unsupported fields through ethtool core masks, rejects monitor mode, copies requested RX/TX values into `wil->tx_max_burst_duration` and `wil->rx_max_burst_duration`, then takes runtime PM and reprograms interrupt moderation through the active TX/RX ops implementation.

## Dependencies

This file depends on netdevice and ethtool core types, runtime PM wrappers in `pm.c`, register access macros, and the TX/RX ops table initialized by `main.c`. It also checks cfg80211 interface type through `ndev->ieee80211_ptr`.

## Integration Points

`netdev.c` calls `wil_set_ethtoolops()` while registering wil6210 netdevices. `interrupt.c` contains the interrupt moderation programming helpers that `txrx_ops.configure_interrupt_moderation` points to for legacy DMA or EDMA. Runtime PM integration prevents register access while the device is suspended.

## Risks

Coalescing values directly affect interrupt latency and RX overflow risk. Monitor mode is explicitly unsupported because its RX path has different assumptions. Any future ethtool coalesce fields must be added to `supported_coalesce_params` and validated, otherwise unsupported userspace input could silently appear accepted or fail unexpectedly.

## Test and Build Signals

Build signals are ethtool API compatibility and availability of `ETHTOOL_COALESCE_USECS`. Runtime tests should verify `ethtool -c` reports hardware-backed values, `ethtool -C rx-usecs N tx-usecs M` updates registers on a running interface, monitor mode returns `-EINVAL`, and runtime-suspended devices are resumed only for the register access window.
