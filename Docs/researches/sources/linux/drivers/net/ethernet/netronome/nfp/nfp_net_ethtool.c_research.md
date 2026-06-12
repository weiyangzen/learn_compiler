# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_ethtool.c

## Purpose
Implements ethtool operations for NFP data vNICs and NFP port/representor devices. It exposes driver info, ring sizing, self-tests, statistics strings/data, RSS and flow steering controls, register dumps, interrupt coalescing, channel counts, link settings, EEPROM/MAC access, module EEPROM, dump collection, pause/FEC hooks, and physical ID blinking.

## Important APIs/Data Structures
- `nfp_net_ethtool_ops` is assigned to data netdevs by `nfp_net_set_ethtool_ops()`.
- `nfp_port_ethtool_ops` is exported for port-like devices and representors.
- Ring APIs include `nfp_net_get_ringparam()`, `nfp_net_set_ringparam()`, `nfp_net_set_ring_size()`, `nfp_net_get_channels()`, and `nfp_net_set_channels()`.
- RSS/flow APIs include `nfp_net_get_rxfh*()`, `nfp_net_set_rxfh*()`, `nfp_net_get_rxnfc()`, and `nfp_net_set_rxnfc()`.
- Coalescing paths include `nfp_net_get_coalesce()` and `nfp_net_set_coalesce()`.
- Dump hooks integrate with app-level `nfp_app_*dump*` functions and debugdump support.

## Control Flow
Ettool callbacks validate requested features against firmware capability bits and netdev state, then either return control BAR state or clone/reconfigure datapath state. Ring and channel setters run through NFP ring reconfiguration instead of mutating live rings in place. RSS and flow-steering operations program firmware-visible tables or mailbox commands. Port-level ops reuse common link, FEC, pause, module, and stats helpers where a physical port exists.

## Dependencies
Depends on NFP net structures, control BAR constants, NFP port helpers, firmware/app dump hooks, NSP information for versioning/module access, and kernel ethtool/netdev APIs.

## Integration Points
PF/VF data devices receive `nfp_net_ethtool_ops`; representors receive `nfp_port_ethtool_ops` in `nfp_repr_init()`. The file bridges user-space ethtool commands to datapath ring reconfig, firmware mailboxes, port NSP state, debug dumps, and hardware statistics.

## Risks
Ettool setters can touch live datapath state and must reject unsupported counts, invalid hash fields, unavailable firmware features, or operations while incompatible offloads are active. Statistics string order must match statistics data order. EEPROM/MAC access depends on hardware-info backing fields and correct magic values. Coalescing uses firmware ME-frequency-derived conversion and can misprogram interrupt moderation if capability parsing is wrong.

## Test/Build Signals
Build signals include ethtool ops signatures matching the kernel tree. Runtime signals include successful `ethtool -i/-g/-G/-l/-L/-c/-C/-x/-X/-n/-N/-S/-d`, stable stats string counts, expected errors for unsupported firmware features, and link/FEC/pause/module commands working only when a physical port is present.
