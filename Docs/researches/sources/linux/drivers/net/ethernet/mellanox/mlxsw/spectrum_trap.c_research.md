# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_trap.c

## Purpose
This file implements Spectrum devlink trap support and trap-to-CPU receive listeners. It defines common and ASIC-specific devlink traps, trap groups, policers, listener registration, trap action changes, group-policer binding, policer programming, sampled-packet reporting, and hardware trap group programming.

## Important APIs/Data Structures
`struct mlxsw_sp_trap_policer_item` binds a devlink policer definition to a hardware policer ID. `struct mlxsw_sp_trap_group_item` maps a devlink trap group to a hardware trap group, priority, and optional fixed-policer rule. `struct mlxsw_sp_trap_item` maps a devlink trap to up to three `mlxsw_listener` entries and marks source traps whose action cannot be changed.

The file defines common policers, common trap groups such as L2/L3 drops, exceptions, ACL, STP, LACP, LLDP, DHCP, neighbour discovery, routing protocols, PTP, and EAPOL, plus a large common trap table mapping devlink generic and driver traps to hardware trap IDs. Spectrum-1 adds ACL sample support via packet sample. Spectrum-2 adds buffer-drop source traps and multi-listener flow action sample support.

## Control Flow
Receive listeners first normalize packets with `mlxsw_sp_rx_listener()`, update per-port RX stats, assign `skb->dev`, and set protocol. Drop and ACL-drop listeners report packets to devlink and consume them. No-mark and marked listeners report to devlink and then pass packets to GRO with appropriate offload marks. PTP and psample listeners adjust skb data back to Ethernet header position before handing packets to PTP or psample.

`mlxsw_sp_devlink_traps_init()` programs a thin CPU policer, initializes the dummy group, registers devlink policers, registers trap groups, and registers traps, with staged rollback. Devlink later calls `mlxsw_sp_trap_init()` to register each hardware listener and `mlxsw_sp_trap_fini()` to unregister in reverse order. `mlxsw_sp_trap_action_set()` toggles listener state for drop/trap actions unless the trap is a fixed source. Group init/set writes HTGT with selected hardware policer and priority. Policer init allocates a free hardware policer, writes QPCR, and set/get operations update rate/burst or query drop counters.

## Dependencies
The file depends on Linux devlink trap APIs, netlink extack, sk_buff, psample metadata, RCU for ACL action cookie lookup, and mlxsw core trap/listener APIs. Internal dependencies include `core.h`, `reg.h`, `spectrum.h`, `spectrum_trap.h`, packet metadata in `mlxsw_skb_cb()`, ACL cookie lookup, PTP receive, sample trigger lookup, and register packers for QPCR and HTGT.

## Integration Points
Devlink registers traps, groups, and policers through this file and calls back into `mlxsw_sp_trap_*` operations. Core RX dispatch invokes the registered `mlxsw_listener` callbacks. ACL offload provides flow action cookies for ACL-drop reports. PTP and sampling subsystems consume selected trapped/mirrored packets. Other modules can query group policer hardware IDs through `mlxsw_sp_trap_group_policer_hw_id_get()`, for example when programming mirror or trap policers.

## Risks
Listener arrays have a hard maximum of three entries, so traps requiring more hardware reasons need careful representation. Source traps reject action changes, and fixed-policer groups reject policer rebinding. Burst sizes must be powers of two. Hardware policer allocation uses a shared bitmap that must stay balanced across thin policer setup and devlink policer lifetimes. Packet listeners push and pull Ethernet headers around devlink/PTP/psample calls; incorrect skb position handling can break consumers. The visible source snapshot has duplicated text around one comment and return statement, making build validation essential.

## Test/Build Signals
Build coverage should include devlink trap, psample, PTP, ACL, and Spectrum-1/Spectrum-2 operation selections. Runtime signals include successful devlink trap/policer/group registration, trap action toggling, group policer binding changes, policer counter queries, packet delivery for control traps, devlink reports for drops and ACL cookies, psample output for ingress/egress/policy samples, and clean unregister on teardown.
