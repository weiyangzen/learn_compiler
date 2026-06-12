# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_repr.h

## Purpose
Defines the public representor data structures and lifecycle/statistics APIs used by NFP apps, port code, and representor implementation.

## Important APIs/Data Structures
- `struct nfp_reprs` is a flexible RCU array of representor netdev pointers.
- `struct nfp_repr_pcpu_stats` stores per-CPU RX/TX packet, byte, and drop counters with `u64_stats_sync`.
- `struct nfp_repr` is the representor private data: netdev, metadata destination, port, app, stats, and app-private pointer.
- `enum nfp_repr_type` distinguishes physical-port, PF, and VF representors.
- Inline helpers identify NFP representor netdevs and extract metadata port IDs.
- Declares allocation, initialization, cleanup, feature transfer, stat increment, and resync functions.

## Control Flow
This header is declarative. Runtime control flows through callers that allocate a representor, initialize it against an app/port/lower PF device, publish it in an `nfp_reprs` set, and later remove it through RCU-safe cleanup helpers.

## Dependencies
Includes `net/dst_metadata.h` and forward-declares app, netdev, net, and port types. It relies on the `nfp_repr_netdev_ops` identity check implemented in `nfp_net_repr.c`.

## Integration Points
Apps use these APIs to manage representor sets. Port code uses `nfp_netdev_is_nfp_repr()` and `nfp_repr` private data to resolve a netdev to an `nfp_port`. RX datapath or app control paths can call `nfp_repr_inc_rx_stats()` when packets hit the CPU.

## Risks
The flexible `reprs[]` array and RCU annotations require callers to respect app locking and synchronization. `nfp_repr_get_port_id()` assumes the representor has a valid metadata destination. Type ordering is part of app array indexing through `NFP_REPR_TYPE_MAX`.

## Test/Build Signals
Build signals include matching declarations with `nfp_net_repr.c` and app users. Runtime signals include successful representor allocation/free, RCU-safe lookup, stable per-CPU stat reads, and correct port ID extraction for switchdev/control-message routing.
