# Research: sources/linux/tools/testing/selftests/drivers/net/team/team_lib.sh

## Purpose
Shared helper library for team-driver traffic tests that builds team devices and measures TCP traffic placement across member links.

## Important APIs/Data Structures
`setup_team`, `start_listening_and_sending`, `stop_sending_and_listening`, `save_tcpdump_outputs`, `clear_tcpdump_outputs`, `did_interface_receive`, and `check_no_traffic`; uses forwarding-library helpers like `simple_if_init`, `tcpdump_start`, `tcpdump_show`, `slowwait`, and `vrf_*` indirectly from sourced libraries.

## Control Flow
`setup_team` removes existing member masters, clears the team address, sets the team mode through `teamnl`, enslaves members, brings the team up, and assigns the requested IP. Traffic helpers start an `iperf3` server and client pair between namespaces, capture packets per interface with tcpdump, count destination-port matches, and provide a no-traffic predicate for failover waits.

## Dependencies
Requires `../../../net/forwarding/lib.sh`, team driver, `teamnl`, `iperf3`, `tcpdump`, network namespaces, and global variables such as `NS1`, `NS2`, `NS2_IP`, and `NODAD` supplied by callers.

## Integration Points
Consumed by `teamd_activebackup.sh` and `transmit_failover.sh` to avoid duplicating team setup and packet-observation logic.

## Risks
The helpers rely on globals and caller cleanup discipline. Tcpdump parsing is text based and tied to port formatting. `iperf3 -t 0` creates a long-lived sender that must be killed to avoid leaking traffic between subtests.

## Test/Build Signals
As a library it has no standalone pass/fail signal; consumers observe nonzero helper returns and packet counts.
