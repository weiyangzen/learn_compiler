# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/rif_mac_profiles_occ.sh

## Purpose
Tests occupancy and edit behavior when all mlxsw RIF MAC profiles are consumed.

## Important APIs and Data Structures
Creates maximum profile count via `create_max_rif_mac_profiles`, then runs replacement, consolidation, shared replacement, and edit tests through `rif_mac_profile_edit_test`. Occupancy is read from devlink `rif_mac_profiles` resource.

## Control Flow
Setup disables IPv6 on two interfaces to avoid extra RIFs. The main test creates one VLAN RIF per profile, edits one MAC successfully, makes two RIFs share a MAC and expects occupancy to drop, then creates another shared RIF and expects changing it to a new MAC to fail because profiles are exhausted.

## Dependencies
Sources `lib.sh` and `devlink_lib.sh`; uses `ip -b`, `ip link set address`, devlink resource size/show, `jq`, and `devlink_reload` cleanup.

## Integration Points
Covers mlxsw MAC profile replacement, consolidation, and exhaustion semantics.

## Risks
The test mutates many VLAN netdevices and relies on devlink reload for cleanup. If count is one, consolidation is skipped. MAC construction must remain valid for the resource size tested.

## Test/Build Signals
Pass signals are successful replacement/consolidation, occupancy dropping by one, and expected failure of shared replacement under exhaustion. Requires two interfaces.
