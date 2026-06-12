# Research: sources/linux/tools/testing/selftests/net/forwarding/vxlan_asymmetric_ipv6.sh

## Purpose
Provides the IPv6 counterpart of the asymmetric VXLAN routing test. It validates IPv6 host reachability across local and remote VLANs over IPv6 VXLAN underlay addresses, and checks that neighbor discovery traffic is decapsulated after learned neighbors are removed.

## Important APIs/data structures
Important functions mirror the IPv4 variant: `hx_create`, `switch_create`, `spine_create`, `ns_switch_create`, `macs_populate`, `macs_initialize`, `ping_ipv6`, and `arp_decap`. The script uses `vx10`/`vx20`, VLAN IDs 10 and 20, `vrf-green`, `vrf-spine`, anycast gateway MAC `00:00:5e:00:01:01`, IPv6 `/128` loopback VTEPs, and external-learn FDB/neighbor entries.

## Control flow
`setup_prepare` configures six interfaces, creates local hosts and the local switch, creates a veth pair to `ns1`, builds the IPv6 spine, enables forwarding inside `ns1`, and populates remote and local MAC mappings. `tests_run` runs `ping_ipv6` and `arp_decap`; the exit trap removes namespace and link state.

## Dependencies
The script sources `lib.sh`, requires `$ARPING`, and depends on `ip`, `bridge`, `ping6_test`, `forwarding_enable`, `vrf_prepare`, `in_ns`, and `mac_get`. VXLAN devices use `udp6zerocsumrx` and `udp6zerocsumtx`.

## Integration points
It couples IPv6 VXLAN tunnel endpoints, bridge VLAN filtering, VRF-routed SVIs, neighbor tables, and external-learn FDB programming. It is useful for detecting regressions where IPv6 neighbor resolution or decapsulation differs from IPv4 behavior.

## Risks
The function name `arp_decap` is retained although IPv6 neighbor discovery is being exercised, which can mislead readers. IPv6 duplicate address detection and route timing may affect setup, so the script uses static addresses and waits through the harness.

## Test/build signals
Positive signals are successful `ping6_test` calls for all path combinations and successful pings after remote neighbor entries are deleted and restored. Failure propagates through `check_err` and `$EXIT_STATUS`.
