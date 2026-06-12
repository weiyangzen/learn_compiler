# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_tc_matchall.c

## Purpose
Implements TC matchall offload for Sparx5. It supports whole-port mirroring through mirror probes and VCAP lookup enabling through goto actions.

## Important APIs/Data Structures
The public entry point is `sparx5_tc_matchall()`. It uses `struct sparx5_mall_entry` entries stored in `sparx5->mall_entries`, TC cookies for lookup, `struct tc_cls_matchall_offload`, and `struct flow_action_entry`.

## Control Flow
Replace requires exactly one action, allocates a mall entry, records source port, action type, ingress/egress direction, and cookie, then handles `FLOW_ACTION_MIRRED` or `FLOW_ACTION_GOTO`. Mirroring parses the monitor port, calls `sparx5_mirror_add()`, initializes baseline stats, and stores the entry. Goto calls `vcap_enable_lookups()` with extack translation for common errors. Destroy looks up by cookie, removes mirror or disables VCAP lookup, then deletes the list entry. Stats look up the entry and returns mirror stats for mirror actions.

## Dependencies
Depends on `sparx5_tc.h`, VCAP API/client headers, `sparx5_main_regs.h`, `sparx5_main.h`, `sparx5_vcap_impl.h`, and mirror APIs from `sparx5_mirror.c`.

## Integration Points
Dispatched by `sparx5_tc.c` for `TC_SETUP_CLSMATCHALL`. Mirror hardware programming is delegated to `sparx5_mirror.c`. Goto lookup enabling prepares VCAP chains used by flower filters.

## Risks
Error paths after allocating a mall entry do not free it before returning, so failed replace attempts can leak memory. Only one action is supported. Stats are supported only for mirror entries, not goto entries.

## Test/Build Signals
Runtime tests include matchall mirror add/delete/stats, duplicate mirror rejection, monitor-port rejection, probe exhaustion, goto chain enable/disable, and extack messages for invalid chains. Build validates TC matchall command and VCAP helper signatures.
