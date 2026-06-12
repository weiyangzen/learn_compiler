# Research: sources/linux/tools/testing/selftests/net/traceroute.sh

## Purpose
`traceroute.sh` is a Linux networking selftest for IPv4 and IPv6 traceroute behavior across namespaces, VRFs, bridges, and ICMP extension reporting. It validates that ICMP error source address selection and RFC 5837 incoming-interface extensions expose the expected hop/interface information.

## Important APIs/Data Structures
The script uses `lib.sh` kselftest helpers (`setup_ns`, `cleanup_ns`, `cleanup_all_ns`, `check_err`, `check_fail`, `log_test`, `log_test_skip`, `require_command`). Its local helpers are `run_cmd`, traceroute version checks, `create_ns`, and `connect_ns`. Topology state is carried in shell variables such as `h1`, `h2`, `r1`, `r2`, `router`, and bridge/VRF names.

## Control Flow
Startup parses `-p` and `-v`, verifies `traceroute6`, `traceroute`, and `jq`, then `run_tests` executes six scenarios. IPv6 tests cover basic multi-router path selection, VRF membership, and ICMP extension output. IPv4 tests cover source-address selection with `net.ipv4.icmp_errors_use_inbound_ifaddr`, VRF membership, and ICMP extension output. Each scenario builds namespaces and veth links, primes neighbor state with ping, runs traceroute with `grep` assertions, logs a kselftest result, and cleans up.

## Dependencies
Requires root/network namespace privileges, `iproute2`, `traceroute`, `traceroute6`, `jq`, `ping`, `ping6` compatibility, bridge and VRF kernel support, and ICMP extension sysctls. ICMP extension subtests require traceroute version at least 2.1.5.

## Integration Points
This file integrates with the selftests/net shell harness through `lib.sh` and is expected to be launched as a standalone kselftest. It exercises kernel ICMP, route lookup, VRF, bridge, and namespace behavior rather than compiler-level logic.

## Risks
The tests are sensitive to traceroute output formatting, installed traceroute version, ICMP rate limiting, route/neigh priming timing, and sysctl availability. `run_cmd` uses `eval` on constructed command strings, so command text must remain controlled. VRF and extension assertions can fail on kernels or userspace tools missing specific features.

## Test/Build Signals
A passing run exits with `EXIT_STATUS` from `lib.sh` and logs each of the six test labels. Skips are expected only for old traceroute binaries lacking ICMP extension support. No build step is required for this shell script.
