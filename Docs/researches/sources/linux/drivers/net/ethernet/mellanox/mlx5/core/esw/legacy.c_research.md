# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/legacy.c

## Purpose
`legacy.c` implements mlx5 E-Switch legacy mode FDB setup, VEPA mode support, legacy vport ACL orchestration, legacy drop statistics, and legacy vport configuration entry points for VLAN, spoof-check, trust, and rate.

## Important APIs/Data Structures
- `esw_legacy_enable()` and `esw_legacy_disable()` enter and leave legacy mode.
- `mlx5_eswitch_set_vepa()` and `_get_vepa()` control VEPA forwarding.
- `esw_legacy_vport_acl_setup()` and `_cleanup()` coordinate legacy ingress and egress ACL setup.
- `mlx5_esw_query_vport_drop_stats()` reads drop counters and vport-down discard stats.
- `mlx5_eswitch_set_vport_vlan()`, `_spoofchk()`, `_trust()`, and `_rate()` implement legacy management controls.
- `esw->fdb_table.legacy` stores FDB/VEPA tables, groups, and VEPA rules.

## Control Flow
Legacy enable creates the legacy FDB table with address, all-multicast, and promiscuous flow groups, initializes VF link state to auto, and enables PF/VF vports with legacy SR-IOV events. Disable turns off vports, removes multicast promiscuous uplink rules, and destroys legacy FDB/VEPA resources. VEPA enable creates a small VEPA table with an uplink-to-FDB rule and a default-to-uplink rule; VEPA disable removes those rules and destroys the VEPA table. Vport ACL setup skips manager vports, then configures ingress ACL and egress ACL with ingress cleanup on egress failure.

## Dependencies
- Includes legacy ACL header, legacy header, mlx5 core, E-Switch, flow steering, flow table pool, and QoS headers.
- Uses FDB namespace access, flow table/group/rule creation, mlx5 vport enable/disable, ACL helper APIs, and QoS rate setting.
- Uses `state_lock` to serialize management operations.

## Integration Points
- Called by E-Switch mode management when switching to/from legacy mode.
- ACL ingress report path is linked through `acl/ingress_lgcy.c`; egress legacy ACL is declared in `acl/lgcy.h`.
- Drop stats aggregate ACL drop counters and firmware vport-down counters.
- QoS rate setting delegates to `mlx5_esw_qos_set_vport_rate()`.

## Risks
- `MLX5_LEGACY_SRIOV_VPORT_EVENTS` is defined here and in `legacy.h`, creating duplicated macro ownership.
- Legacy FDB table creation relies on preserving the last two entries for allmulti/promisc; small or unexpected table sizes would be unsafe.
- VEPA setup has two rules with shared cleanup; failure after the first rule must correctly delete it.
- VLAN set allows clearing VLAN outside legacy mode for libvirt compatibility, but rejects setting VLAN outside legacy mode.
- Spoof-check updates vport state before ACL reprogramming and must restore on error.

## Test/Build Signals
- Test legacy mode enable/disable with VF vports and legacy SR-IOV events.
- Exercise VEPA on/off, allmulti/promisc rules, VLAN set/clear, spoof-check, trust, and rate settings.
- Verify drop stats include ingress/egress ACL counters and vport-down discard counters on capable devices.
- Watch logs for FDB/VEPA table and flow group creation warnings.
