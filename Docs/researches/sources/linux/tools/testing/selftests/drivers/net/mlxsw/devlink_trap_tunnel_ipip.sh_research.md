# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_ipip.sh

## Purpose
Tests IPv4 GRE tunnel decapsulation exception handling in mlxsw, specifically the `decap_error` devlink trap.

## Important APIs and Data Structures
Defines a four-interface topology with H1, a switch-side GRE tunnel `g1`, and an underlay peer in a second VRF. Helpers `ipip_payload_get`, `ecn_payload_get`, `ecn_decap_test`, and `no_matching_tunnel_test` craft GRE/IP payloads for ECN mismatch, wrong source, unexpected key, missing key, and wrong key cases.

## Control Flow
Setup enables forwarding and VRFs, configures `swp1`, `rp1`, `rp2`, creates GRE tunnel `g1` with `tos inherit`, and installs clsact on `swp1`. `decap_error_test` runs ECN cases, source validation, key mismatch cases, then recreates the tunnel with a key to test the opposite key expectations. Each case sends underlay packets from VRF2 and verifies decap trap plus no egress forwarding.

## Dependencies
Sources `lib.sh`, `tc_common.sh`, and `devlink_lib.sh`; uses `tunnel_create`, `tunnel_destroy`, `ip vrf exec`, `$MZ`, `tc filter`, `tc_check_packets`, and `devlink_trap_exception_test`.

## Integration Points
Covers mlxsw tunnel parser and tunnel lookup integration for GRE/IP decapsulation. It connects kernel tunnel netdevices, underlay VRFs, and devlink exception counters.

## Risks
Payloads are hand-encoded and assume exact GRE/IP header layout. Recreating `g1` mid-test changes state that cleanup also owns, so failures in the middle can leave tunnel state inconsistent until the exit trap. ECN behavior is sensitive to tunnel configuration and kernel decap rules.

## Test/Build Signals
The only `ALL_TESTS` entry is `decap_error_test`. Passing signals are trap counter increments and zero tc egress packets for traffic that should be dropped before forwarding. Requires four interfaces and GRE tunnel support.
