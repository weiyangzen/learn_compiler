# Research: sources/linux/tools/testing/selftests/net/forwarding/tc_vlan_modify.sh

## Purpose
This selftest validates the tc VLAN modify action on ingress and egress. It confirms that packets initially isolated by different VLAN IDs can communicate after tc rewrites their VLAN IDs.

## Important APIs/Data Structures
`ALL_TESTS` includes `vlan_modify_ingress` and `vlan_modify_egress`. The topology has two hosts and two switch ports with VLAN-aware bridge state for VLANs 65 and 85, plus clsact qdiscs on switch ports.

## Control Flow
Setup creates the host and switch topology with separated VLANs. Each test first confirms IPv4 and IPv6 pings fail across mismatched VLANs. It then installs tc flower rules with `action vlan modify id ...` at ingress or egress on both switch ports, verifies pings succeed, logs the result, and removes filters.

## Dependencies
It sources `lib.sh`, sets `CHECK_TC=yes`, and requires `tc flower`, VLAN modify action, bridge VLAN support, IPv4/IPv6 ping helpers, and forwarding selftest setup.

## Integration Points
The file integrates tc VLAN header rewriting with bridge VLAN forwarding decisions. It validates that VLAN modification at both ingress and egress can map traffic into the peer's VLAN domain.

## Risks
The initial failure checks assume strict VLAN isolation. Hardware offload may apply VLAN modification at a different pipeline stage than software. Cleanup must remove filters to restore isolation between test variants.

## Test/Build Signals
Signals are expected ping failures before rewrite and ping successes after rewrite for IPv4 and IPv6. There is no build phase.
