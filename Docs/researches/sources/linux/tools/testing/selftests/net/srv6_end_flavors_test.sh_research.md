# Research: sources/linux/tools/testing/selftests/net/srv6_end_flavors_test.sh

## Purpose
`srv6_end_flavors_test.sh` validates SRv6 `End` behavior with the PSP flavor. It creates a four-router SRv6 topology and checks that hosts remain reachable through policies that mix plain `End` nodes and `End flavors psp` nodes.

## Important APIs and Data Structures
The script uses randomized namespace suffix `RDMSUFF`, dummy device `dum0`, router-to-host device `veth1`, local SID table `90`, underlay prefix `fcf0:0`, host prefix `cafe`, locator `fcff`, and function IDs `END_FUNC=000e` and `END_PSP_FUNC=0ef1`. Helpers parse compact route policy elements with `__get_srv6_rtcfg_id` and `__get_srv6_rtcfg_op`.

## Control Flow
Preflight checks require root, command availability, dummy support, iproute2 PSP support, and kernel PSP support. Setup creates routers 1-4 and hosts 1-2, links every router pair, configures underlay addresses and local SID reachability, installs default `End` behavior per router, attaches hosts to routers 1 and 2, and installs IPv6 inline SRv6 policies. Tests validate all router pair connectivity, host-to-gateway connectivity, and host-to-host connectivity through PSP-flavored SRv6 paths.

## Dependencies
It depends on `ip`, `ping`, `sysctl`, `grep`, `cut`, `sed`, `sort`, `xargs`, root privileges, network namespaces, dummy/veth support, IPv6 forwarding, proxy NDP, SRv6 inline encapsulation, and `seg6local action End flavors psp`.

## Integration Points
The file is a kselftest shell topology. It directly probes iproute2 and kernel support before building the main topology, then uses iproute2 route additions to exercise the SRv6 data path.

## Risks
The script uses `set -e` during setup and cleanup maps setup failures to kselftest skip, so late setup errors may be reported as skipped rather than failed. PSP support checks create temporary namespaces and routes; cleanup correctness is important. The topology creates many veth links and route entries, increasing setup fragility.

## Test/Build Signals
Success prints router, gateway, and PSP host test sections plus final counts with zero failures. Missing required commands, dummy device support, iproute2 flavor support, or kernel flavor support exits with skip code `4`.
