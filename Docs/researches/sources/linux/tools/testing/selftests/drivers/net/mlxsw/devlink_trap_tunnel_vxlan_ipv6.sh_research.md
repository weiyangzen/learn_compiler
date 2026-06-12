# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_vxlan_ipv6.sh

## Purpose
IPv6-underlay/overlay variant of the VXLAN tunnel trap test for mlxsw, covering `decap_error` and `overlay_smac_is_mc`.

## Important APIs and Data Structures
Creates `vx1` with IPv6 local address, `udp6zerocsumrx/tx`, VNI 1000, and `$VXPORT`. Payload functions construct IPv6 inner packets with ECN, reserved bits, short headers, and multicast source MAC. Tests use tc flower over `protocol ipv6`.

## Control Flow
The script initializes H1, bridge `br1`, IPv6 VXLAN device, router port `rp1`, and VRF2 peer `rp2`. Decap tests inject outer IPv6 UDP/VXLAN packets and verify `decap_error`; overlay SMAC test injects an inner multicast source MAC and verifies the drop trap.

## Dependencies
Sources forwarding `lib.sh`, `tc_common.sh`, `devlink_lib.sh`; depends on `ip -6`, VXLAN IPv6 support, `tc`, `$MZ -6`, `mac_get`, and devlink trap test helpers.

## Integration Points
Integrates mlxsw IPv6 VXLAN decapsulation with bridge forwarding and devlink tunnel trap reporting. It checks that IPv6 variants follow the same trap semantics as IPv4.

## Risks
Hand-built IPv6 payloads and fixed VNI values make the test brittle to topology edits. IPv6 zero-checksum VXLAN options and hardware support are prerequisites. Some malformed packets cannot be matched precisely, so tc filters intentionally use broad or skip flags.

## Test/Build Signals
Passes when exception/drop trap tests observe counter movement and malformed traffic does not egress `swp1`. Runtime selftest only; requires four netdevs, VXLAN IPv6, and mlxsw trap support.
