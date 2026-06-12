# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_mirror.c

## Purpose
Implements TC matchall mirror offload support for Sparx5. It allocates one of three hardware mirror probes, binds a source port mask, direction, and monitor port, and reports mirror statistics from the source netdev counters.

## Important APIs/Data Structures
The public entry points are `sparx5_mirror_add()`, `sparx5_mirror_del()`, and `sparx5_mirror_stats()`. They operate on `struct sparx5_mall_entry`, whose `port`, `ingress`, `cookie`, and `mirror.port` fields are populated by TC matchall code. Hardware state is represented through `ANA_AC_PROBE_PORT_CFG`, `ANA_AC_PROBE_PORT_CFG1`, `ANA_AC_PROBE_CFG`, and `QFWD_FRAME_COPY_CFG`.

## Control Flow
`sparx5_mirror_add()` rejects source equal to monitor, calls `sparx5_mirror_get()` to reuse an existing compatible probe or find an empty one, checks duplicate source membership, then programs port mask, direction, and monitor port. `sparx5_mirror_del()` removes the source port and, if no sources remain, disables the probe and points the monitor at `n_ports`. `sparx5_mirror_stats()` snapshots `sparx5_get_stats64()` and returns deltas through `flow_stats_update()`.

## Dependencies
Depends on `sparx5_main.h`, `sparx5_main_regs.h`, `sparx5_tc.h`, register access helpers `spx5_rd()` and `spx5_rmw()`, and kernel flow stats helpers. It uses `is_sparx5()` because Sparx5 has a second 32-bit probe port-mask register.

## Integration Points
Called by `sparx5_tc_matchall.c` for `FLOW_ACTION_MIRRED`. The mirror probe model integrates TC cookies with the shared `sparx5->mall_entries` list and netdev statistics.

## Risks
There are only three probes, so otherwise valid TC rules can fail with `-ENOENT`. A source port cannot be a monitor port for any probe. Statistics are source-netdev counter deltas, so unrelated traffic on the source port contributes to mirror stats.

## Test/Build Signals
Compile coverage comes from the Sparx5 Ethernet driver build. Runtime signals are TC matchall mirror add/delete errors, extack messages in `sparx5_tc_matchall.c`, register programming of probe masks, and `tc -s filter` showing immediate hardware stats deltas.
