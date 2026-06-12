# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/ingress_rif_conf_1q.sh

## Purpose
Checks ingress RIF behavior on a VLAN-aware 802.1Q bridge, especially VID-to-FID mapping before and after bridge VLAN RIF creation.

## Important APIs and Data Structures
Important functions are `bridge_rif_add`/`del`, `vid_map_rif`, and `rif_vid_map`. The RIF is represented by VLAN netdevice `br0.10`, while `swp1` and `swp2` are bridge ports with VLAN 10.

## Control Flow
After setup, `vid_map_rif` first creates the VID mapping then the VLAN RIF; `rif_vid_map` creates the RIF first then adds the port. Both cases send H1 VLAN traffic toward H3 and validate hardware routing through an egress tc filter on `swp3`.

## Dependencies
Sources `lib.sh`, `tc_common.sh`, and `devlink_lib.sh`; uses `bridge vlan`, `vlan_create`, `devlink_resource_occ_get`, `ping_do`, and tc packet checks.

## Integration Points
Integrates mlxsw VLAN-aware bridge FID handling with RIF creation and ingress routing decisions.

## Risks
The 802.1Q model has a single VID-to-FID mapping per VID, so the second case validates reachability rather than a distinct hardware map. Addrgen suppression and cleanup ordering are important to keep RIF counts deterministic.

## Test/Build Signals
Successful test sees one RIF resource added and at least ten hardware-routed packets for both `ALL_TESTS` entries. Requires six netdevs.
