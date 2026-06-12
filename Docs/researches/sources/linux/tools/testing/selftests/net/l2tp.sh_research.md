# Research: sources/linux/tools/testing/selftests/net/l2tp.sh

## Purpose
This script creates an L2TPv3 topology between two host namespaces through a router namespace and verifies IPv4 and IPv6 tunnel traffic before, during, and after transport-mode IPsec protection.

## Important APIs and Data Structures
It uses `host_1`, `host_2`, and `router` namespaces from `lib.sh`. `setup_l2tp_ipv4()` and `setup_l2tp_ipv6()` create L2TP tunnels and sessions with fixed tunnel/session IDs. `setup_ipsec()` installs matching XFRM ESP transport policies and states for IPv4 and IPv6 transport endpoints. `run_ping()` performs direct tunnel and routed loopback pings.

## Control Flow
`run_tests()` builds the namespace topology, verifies baseline L2TP connectivity, installs IPsec and verifies again, performs additional explicit IPsec checks, tears IPsec down, and verifies L2TP still works. The main option parser supports verbose output and pause-on-fail, then prints pass/fail totals.

## Dependencies
It depends on bash, `lib.sh`, iproute2 `l2tp` and `xfrm` commands, ping/ping6, IPv4/IPv6 forwarding, ESP `rfc4106(gcm(aes))` support, and root privileges.

## Integration Points
The script tests the interaction of L2TPv3 tunnel devices, routing through loopback addresses, and XFRM transport-mode protection. It uses shared namespace helpers for setup and cleanup.

## Risks
Hardcoded tunnel IDs, session IDs, addresses, and XFRM SPIs are safe inside namespaces but can be brittle if setup partially fails. Some failures in `setup_ipsec()` use `run_cmd` and logging rather than immediate abort, so later pings are the main behavior signal.

## Test/Build Signals
No build step exists. Each ping logs `[ OK ]` or `[FAIL]`; the script prints total passed and failed counts and exits with failure if any logged test failed.
