# Research: sources/linux/drivers/net/ethernet/apm/xgene-v2/ethtool.h

## Purpose
- This header defines the v2 ethtool statistic descriptor structs and MAC hardware counter register addresses.
- It also declares the ethtool ops installer used during v2 probe.

## Important APIs/Data Structures
- `struct xge_gstrings_stats` holds an ethtool statistic name and an offset into driver private data.
- `struct xge_gstrings_extd_stats` holds a statistic name, CSR address, and accumulated value.
- Register constants cover RX/TX frame-size buckets, FCS/alignment/length/code/carrier errors, multicast/broadcast/control/pause counters, drops, jabber, oversize/undersize, fragments, and collision/defer counters.

## Control Flow
- The header has no runtime flow, but its register constants drive `xge_mac_get_extd_stats()` in `ethtool.c`.
- `xge_set_ethtool_ops()` is called by `main.c` probe to connect the callbacks to the netdev.

## Dependencies
- Requires ethtool string length definitions and `struct net_device` from the including `main.h` context.
- Paired directly with `ethtool.c` and indirectly with `enet.c` CSR access.

## Integration Points
- Provides names and hardware addresses needed for ethtool stats integration.
- The installer prototype lets `main.c` avoid depending on the internal `ethtool_ops` symbol.

## Risks
- Any incorrect counter address results in misleading `ethtool -S` output.
- Because extended stat values are stored in the descriptor structure, type/width choices affect wrap and accumulation behavior.

## Test/Build Signals
- Build signal is successful compilation of the stats arrays in `ethtool.c` against these definitions.
- Runtime signal is coherent ethtool stat naming and counter changes under traffic.
