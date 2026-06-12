# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_repr.c

## Purpose
Implements NFP representor netdev behavior for physical, PF, and VF switch ports. It handles representor allocation/init/cleanup, TX forwarding through metadata destinations, port and host statistics, feature inheritance, MTU changes, offload stats, RCU-managed representor sets, and resync after physical ports become invalid.

## Important APIs/Data Structures
- `nfp_repr_netdev_ops` provides representor netdev operations.
- `nfp_repr_init()` binds a representor to an app, port, lower PF netdev, and control-message port ID.
- `nfp_repr_alloc_mqs()`, `nfp_repr_free()`, `nfp_repr_clean_and_free()`, and `nfp_reprs_clean_and_free*()` manage lifetime.
- `nfp_repr_inc_rx_stats()` and internal TX stat helpers maintain per-CPU CPU-hit stats.
- `nfp_reprs_resync_phys_ports()` removes representors for ports marked `NFP_PORT_INVALID`.

## Control Flow
TX drops old dst metadata, attaches a `METADATA_HW_PORT_MUX` destination pointing at the lower PF device, queues the skb, and updates CPU-hit TX stats. Open configures the physical port then calls app representor open; stop reverses this through app stop and port deconfigure. Initialization allocates metadata dst, sets netdev/ethtool ops, derives features from representor capability TLV bits, lets the app initialize private state, then registers the netdev.

## Dependencies
Uses metadata dst APIs, NFP app representor hooks, NFP control capability bits, NFP port helpers, NFP SR-IOV VF ndo callbacks, MAC/vNIC stats offsets, RCU, RTNL, and per-CPU u64 stats.

## Integration Points
Representors are created by apps and use `nfp_port_ethtool_ops` from the ethtool file. PF port refresh calls `nfp_reprs_resync_phys_ports()` to remove invalid physical representors. Netdev SR-IOV callbacks route to `nfp_app_set_vf_*()` helpers.

## Risks
Representor sets are RCU-protected, so cleanup must preclean app state, clear pointers, synchronize RCU, and only then unregister/free. Stats for VF/PF ports are intentionally direction-flipped relative to vNIC counters. Feature exposure depends on lower-device and firmware representor capability bits; enabling unsupported offloads can misroute packets or produce bad checksums.

## Test/Build Signals
Build signals include netdev ops signatures and exported ethtool ops availability. Runtime signals include representor registration, TX forwarding through lower PF netdev, correct `ip -s link` and offload stats, MTU propagation through app hooks, feature changes constrained by lower device, and representors disappearing cleanly after port invalidation.
