# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/rif_mac_profiles.sh

## Purpose
Tests that changing a RIF MAC profile updates source MAC used for routed packets without affecting other RIFs.

## Important APIs and Data Structures
Builds a two-port IPv4 router between H1 and H2. `h1_to_h2` and `h2_to_h1` install egress hardware filters and host ingress filters matching expected source MACs. `mac_profile_test` changes `rp2` MAC twice and restores it.

## Control Flow
Setup creates VRFs, host routes, router ports with clsact, and forwarding. For each MAC profile state, traffic is sent in both directions. The test requires hardware forwarding and host-side receipt with the current RIF source MAC.

## Dependencies
Sources `lib.sh`, `tc_common.sh`, and `devlink_lib.sh`; uses mausezahn, tc flower, neighbor replacement, `mac_get`, devlink resource size gating, and forwarding helpers.

## Integration Points
Integrates mlxsw RIF MAC profile update logic with actual routed packet rewrite behavior.

## Risks
The script skips tests when only one MAC profile is available. It cannot match source MAC in egress ACL after routing, so host ingress filters are needed. Neighbor cleanup includes lladdr-specific deletes that must match inserted entries.

## Test/Build Signals
Pass means ten hardware-forwarded packets and ten host-ingress packets with expected source MAC for each direction/profile state. Requires four interfaces.
