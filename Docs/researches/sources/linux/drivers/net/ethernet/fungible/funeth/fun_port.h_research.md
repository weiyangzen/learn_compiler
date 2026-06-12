# Research: sources/linux/drivers/net/ethernet/fungible/funeth/fun_port.h

## Purpose
Defines enumerated hardware statistic keys for Fungible Ethernet port MAC and FEC counters.

## Important APIs/Data Structures
- `enum port_mac_rx_stats` assigns numeric IDs to RX MAC counters such as octets, alignment errors, pause frames, good frames, FCS errors, multicast/broadcast packets, size buckets, and class-based flow-control pause counters.
- `enum port_mac_tx_stats` assigns TX MAC counter IDs for transmitted octets/frames, pause frames, errors, unicast/multicast/broadcast packets, size buckets, and flow-control pause counters.
- `enum port_mac_fec_stats` assigns FEC correctable and uncorrectable counter IDs.
- Each enum ends with a `*_STATS_MAX` value used as a count boundary.

## Control Flow
The header has no executable flow. Other Ethernet code can use these enum values as keys for port-stat read commands or as indexes into ethtool statistic arrays.

## Dependencies
No external includes are needed. The values must match firmware/hardware stat-key definitions used by Fungible admin or port commands.

## Integration Points
Included by Fungible Ethernet implementation files that expose port statistics through ethtool or devlink. The stats are also related to DMA-backed stat storage in `struct funeth_priv` from `funeth.h`.

## Risks
The numeric values are firmware ABI. Reordering or renumbering breaks statistic reads even if the code still compiles. Counter names distinguish Ethernet, interface, size-bucket, pause, and FEC groups; callers must map RX/TX/FEC keys to the correct command namespace.

## Test/Build Signals
Build signals are simple include correctness. Runtime validation is ethtool/stat command output where each key returns plausible values and `*_STATS_MAX` matches the number of names/read operations used by the caller.
