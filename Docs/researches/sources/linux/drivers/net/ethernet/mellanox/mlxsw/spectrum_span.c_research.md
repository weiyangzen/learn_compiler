# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_span.c

## Purpose
This file implements Spectrum SPAN/mirroring support. It manages analyzer sessions, mirrored destination resolution, hardware analyzer programming, ingress/egress/global mirror trigger binding, analyzed-port bookkeeping, and ASIC-generation-specific SPAN operation tables.

## Important APIs/Data Structures
`struct mlxsw_sp_span` is allocated with a flexible array of `struct mlxsw_sp_span_entry` sessions and owns trigger ops, entry ops, analyzed port list, trigger entry list, policer base state, and active entry count. `struct mlxsw_sp_span_analyzed_port` reference-counts per-local-port ingress or egress analysis and enables egress mirror buffering when needed. `struct mlxsw_sp_span_trigger_entry` records a bound trigger, local port, span ID, probability rate, and selected trigger ops.

Entry ops implement destination classes: unsupported CPU on Spectrum-1, CPU-as-physical on Spectrum-2+, physical port, VLAN upper, GRE tap IPv4, GRE tap IPv6, and a no-op invalidation path. Trigger ops are split into port triggers using MPAR and global triggers using MPAGR/MOMTE on newer ASICs.

## Control Flow
`mlxsw_sp_span_init()` allocates state using the `MAX_SPAN` resource, initializes entries, calls the selected ASIC ops, registers devlink resource occupancy, and sets up respin work. `mlxsw_sp_span_agent_get()` selects destination ops, computes `mlxsw_sp_span_parms`, applies policer/session parameters, reuses or creates an analyzer entry, and returns the session ID. Creation optionally establishes a policer ID base, programs MPAT if offloadable, and reference-counts shared entries.

Tunnel destination flow validates GRE device flags, fixed TTL, inherited TOS, route reachability, neighbour MAC resolution, bridge/VLAN/LAG lowering, and final mlxsw port ownership. Failures mark the destination unoffloadable by clearing `dest_port`. `mlxsw_sp_span_respin_work()` runs under RTNL and recomputes dynamic parameters for active non-static destinations, reprogramming hardware if route/neighbour/topology data changed.

Trigger binding verifies a live span ID, reuses compatible trigger entries, or creates a new entry and calls bind ops. Port triggers program MPAR directly. Spectrum-2 global triggers program MPAGR once and enable/disable per traffic class through MOMTE.

## Dependencies
The implementation depends on Linux bridge, VLAN, neighbour, route, LAG, GRE, IPv6 tunnel, RTNL, workqueue, and refcount APIs. Internal dependencies include `spectrum.h`, `spectrum_ipip.h`, `spectrum_span.h`, `spectrum_switchdev.h`, mlxsw register packers such as MPAT/MPAR/MPAGR/MOMTE/MOGCR, headroom buffer helpers, and port/device lookup helpers.

## Integration Points
Switchdev calls `mlxsw_sp_span_respin()` after bridge, VLAN, FDB, or multicast state changes so tunnel mirroring can track topology. Sampling and trap code use the SPAN session identifiers described in the header. QoS/buffer handling interacts through egress mirror buffer enablement. ASIC-specific core setup selects `mlxsw_sp1_span_ops`, `mlxsw_sp2_span_ops`, or `mlxsw_sp3_span_ops`.

## Risks
Offloadability depends on live routing and neighbour state, so transient neighbour misses intentionally leave sessions unoffloaded until a respin succeeds. Policer base management requires all active mirror policers to fit one contiguous hardware range derived from the first policer ID. Trigger rate bounds differ between MPAR and MPAGR. Egress buffer enable/disable is tied to reference counts and can leak or underflow if analyzed-port get/put calls are unbalanced. The file contains duplicated tokens in the visible source snapshot, so parser/build validation is an important signal.

## Test/Build Signals
Build signals include configurations with and without `CONFIG_NET_IPGRE` and `CONFIG_IPV6_GRE`, because GRE ops are conditional. Runtime validation should cover mirror-to-port, mirror-to-CPU on Spectrum-2+, VLAN and GRE remote mirroring, SPAN policer use, ingress/egress triggers, global drop/ECN triggers, route/neighbour changes causing respin, and teardown warnings for non-empty trigger/analyzed-port lists.
