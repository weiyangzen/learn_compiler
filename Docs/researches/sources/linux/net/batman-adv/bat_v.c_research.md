# Research: sources/linux/net/batman-adv/bat_v.c

## Purpose
`bat_v.c` implements the BATMAN V algorithm integration layer. It connects the ELP and OGMv2 subprotocols to the algorithm registry, provides throughput-based neighbor/originator/gateway metrics, and supplies netlink dump callbacks.

## Important APIs/Data Structures
The key algorithm object is `batadv_batman_v`, a `struct batadv_algo_ops` named `BATMAN_V`. Important public functions are `batadv_v_init`, `batadv_v_hardif_init`, `batadv_v_mesh_init`, and `batadv_v_mesh_free`. Metrics use `hardif_neigh->bat_v.throughput`, `neigh_ifinfo->bat_v.throughput`, gateway bandwidth fields, and ELP/OGMv2 private hard-interface data.

## Control Flow
Interface enable starts ELP and OGMv2 resources, rolling back ELP on OGMv2 failure. Interface activation updates ELP originator data and immediately marks the interface active because BATMAN V has no OGM queueing mechanism in this layer. Neighbor comparison subtracts throughput values. Originator and neighbor dump callbacks walk RCU-protected lists and hash buckets, emitting throughput and last-seen attributes. Gateway selection chooses the gateway with the best effective throughput, defined as min(path throughput, advertised down bandwidth), with eligibility gated by a configurable threshold.

## Dependencies
The file depends on `bat_v_elp.h`, `bat_v_ogm.h`, algorithm registry, gateway client, hard-interface helpers, originator/neigh-ifinfo APIs, hash storage, netlink, logging, RCU, krefs, and workqueue/skbuff facilities.

## Integration Points
`batadv_v_init` registers receive handlers for `BATADV_ELP` and `BATADV_OGM2`, then registers the BATMAN V algorithm. `bat_v_elp.c` handles neighbor discovery and hard-interface throughput measurements; `bat_v_ogm.c` handles network-wide OGMv2 propagation. Kconfig and `bat_v.h` make the entire layer optional.

## Risks
Throughput units are mixed between internal 100 kbps values and netlink-scaled values, so conversions must remain consistent. Gateway selection must handle missing router or neigh-ifinfo refs without leaking. Interface enable rollback must keep ELP/OGMv2 resources balanced. Optional compilation requires stubs to match real prototypes.

## Test/Build Signals
Build with `CONFIG_BATMAN_ADV_BATMAN_V=y` and disabled. Runtime signals include `BATMAN_V` in routing algorithm dumps, ELP/OGM2 handler registration, successful interface enable/disable, netlink neighbor/originator/gateway dumps showing throughput, and gateway switching only when threshold criteria are met.
