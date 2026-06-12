# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/rif_bridge.sh

## Purpose
Tests bridge RIF resource creation/removal as bridge/LAG/port membership changes in mlxsw.

## Important APIs and Data Structures
Creates two LAGs with teamd, VLAN-aware bridge `br1`, enslaves `lag1`, and uses devlink `rifs` occupancy in tests `bridge_rif_add`, `bridge_rif_nomaster`, `bridge_rif_remaster`, `bridge_rif_nomaster_addr`, `bridge_rif_nomaster_port`, and `bridge_rif_remaster_port`.

## Control Flow
Setup creates LAGs, bridge, and physical port memberships. Tests add an address to the bridge to create a RIF, remove/re-add LAG or physical port membership, and verify RIF occupancy deltas. The address-on-LAG case checks migration from bridge RIF to LAG RIF on deslavement.

## Dependencies
Sources `lib.sh` and `devlink_lib.sh`; requires `REQUIRE_TEAMD=yes`, `team_create`, `devlink_resource_occ_get`, `__addr_add_del`, and setup wait helpers.

## Integration Points
Integrates bridge RIF lifetime with LAG membership and physical port carrier state in mlxsw.

## Risks
RIF resource changes are asynchronous, so sleeps are used. Teamd/LACP availability is required. State changes build on previous tests, so ordering in `ALL_TESTS` matters.

## Test/Build Signals
Pass means exact RIF occupancy deltas for each membership transition. Requires two interfaces and teamd.
