# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_ipip6.sh

## Purpose
IPv6 counterpart of the GRE decapsulation exception test, validating `decap_error` for ip6gre tunnel packets on mlxsw.

## Important APIs and Data Structures
Uses `h1_create`, `vrf2_create`, `switch_create`, `ipip_payload_get`, `ecn_decap_test`, and `no_matching_tunnel_test`. The tunnel `g1` is `ip6gre` with local/remote `2001:db8:3::1/::2`, `tos inherit`, `ttl inherit`, and optional key reconfiguration.

## Control Flow
The script prepares IPv6-only host, underlay, and tunnel state, then `decap_error_test` injects outer IPv6 GRE packets from VRF2. It tests ECN mismatch, wrong remote source address, unexpected key on an unkeyed tunnel, and missing/wrong key after recreating the tunnel as keyed.

## Dependencies
Sources the same forwarding libraries as the IPv4 tunnel script and depends on `ip -6`, `ip6gre`, `ip vrf exec`, `$MZ -6`, tc flower over IPv6, and devlink exception helpers.

## Integration Points
Integrates Linux ip6gre tunnel devices with mlxsw hardware decapsulation and devlink exception trap reporting. It verifies both tunnel lookup and IPv6 parser behavior.

## Risks
IPv6 payload encoding is manual and easy to break if address or header assumptions change. It relies on hardware support for ip6gre offload and exact devlink trap naming. Mid-test tunnel recreation must remain synchronized with cleanup.

## Test/Build Signals
Pass criteria are `devlink_trap_exception_test decap_error` success and zero egress tc hits for malformed decapsulated packets. Runtime-only; requires four interfaces, IPv6 GRE support, and mlxsw devlink traps.
