# Research: sources/linux/tools/testing/selftests/net/macvlan_mcast_shared_mac.sh

## Purpose
This shell test verifies multicast delivery to a macvlan bridge-mode interface when the incoming frame source MAC equals the macvlan's own MAC address, a VRRP-like shared MAC scenario.

## Important APIs/Data Structures
- `SHARED_MAC` is assigned to both the source veth and `macvlan0`.
- `MCAST_ADDR` is the IPv4 multicast destination for ping traffic.
- `setup` creates source and bridge namespaces, veth pair, macvlan, addresses, and all-multicast mode.
- `test_macvlan_mcast_shared_mac` captures one ICMP packet with tcpdump and checks the pcap line count.

## Control Flow
The script checks for `tcpdump`, installs cleanup trap, builds the topology, starts tcpdump on `macvlan0`, waits until tcpdump is listening, sends multicast pings from the source namespace, waits for capture completion, and exits pass if at least one packet was captured.

## Dependencies
It depends on `lib.sh`, `iproute2`, network namespaces, veth, macvlan bridge mode, `ping`, `tcpdump`, `timeout`, and root privileges.

## Integration Points
It uses `setup_ns`, `cleanup_ns`, `slowwait`, and kselftest status constants from `lib.sh`.

## Risks
Tcpdump startup timing can flake if capture output changes or the host is slow. Multicast handling may depend on sysctls or device filtering. Temporary capture files are global variables created inside the test and removed by cleanup.

## Test/Build Signals
Success prints `[ OK ]` and exits `ksft_pass`; missing tcpdump exits `ksft_skip`; no captured ICMP exits `ksft_fail`.
