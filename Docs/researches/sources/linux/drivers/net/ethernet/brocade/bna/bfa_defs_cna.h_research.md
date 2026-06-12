# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfa_defs_cna.h

## Purpose
`bfa_defs_cna.h` defines CNA/CEE-facing data structures for port statistics, LLDP, DCBX, CEE status, and CEE statistics. It is the schema used by firmware responses and BNA management paths for converged network adapter state.

## Important APIs/data structures
- `struct bfa_port_fc_stats` and `struct bfa_port_eth_stats` define Fibre Channel and Ethernet physical port counters.
- `union bfa_port_stats_u` lets consumers treat port stats by mode.
- CEE constants define LLDP string length, DCBX priority count, priority-group count, and LLDP system capability bits.
- `struct bfa_cee_lldp_str`, `struct bfa_cee_lldp_cfg`, and `struct bfa_cee_dcbx_cfg` model LLDP identity/description fields and DCBX priority/PFC/FCoE/iSCSI negotiation.
- `enum bfa_cee_dcbx_version`, `enum bfa_cee_lls`, and `enum bfa_cee_status` encode protocol version, logical-link state, and CEE physical/loopback state.
- `struct bfa_cee_attr` and `struct bfa_cee_stats` are the main CEE query and counter payloads.

## Control flow
The file is declarative. Firmware fills packed CEE attribute/stat buffers, `bfa_cee.c` copies them from DMA memory, and endian-fixup code normalizes selected fields before higher layers consume them.

## Dependencies
It includes `bfa_defs.h` and relies on packed structure layout, Ethernet address length, and shared integer types. Consumers must handle firmware byte order explicitly.

## Integration points
The CEE module uses `struct bfa_cee_attr` and `struct bfa_cee_stats` for mailbox operations. Port-stat definitions can be integrated into ethtool or management reporting paths for CNA adapters.

## Risks
The packed layouts likely mirror firmware ABI; adding, reordering, or resizing fields can break DMA response parsing. `bfa_cee_stats` uses 32-bit counters while port stats use 64-bit counters, so rollover expectations differ. Comments contain domain-specific labels such as FCoE/iSCSI priority maps that callers must interpret consistently.

## Test/build signals
Build signals include successful CEE and BNA compilation. Runtime signals include correctly formatted LLDP remote data, DCBX priority/PFC maps, CEE status, and monotonically sensible LLDP/DCBX counters after endian conversion.
