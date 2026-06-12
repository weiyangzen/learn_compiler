# Research: sources/linux/tools/testing/selftests/drivers/net/team/decoupled_enablement.sh

## Purpose
This script verifies decoupled RX and TX enablement of team member interfaces. It ensures disabling TX stops packets from leaving, while disabling RX allows transmission but prevents successful ping reception.

## Important APIs/data structures
It creates two namespaces with veth `eth0` and team devices `test_team1`/`test_team2`. Globals include IPv4/IPv6 addresses, member list `MEMBERS=("eth0")`, ping timing variables, and helper functions `environment_create`, `set_option_value`, `try_ping`, `did_interface_receive_icmp`, and mode-specific TX/RX tests.

## Control flow
The script parses optional `-4` to switch from IPv6 to IPv4, sources shared net/team libraries, creates namespaces and receiver team, then runs TX and RX enablement tests for `broadcast`, `roundrobin`, and `random` modes. It uses `teamnl setoption` to toggle `tx_enabled` or `rx_enabled`, pings between namespaces, and uses tcpdump on the receiver member to check whether ICMP was transmitted.

## Dependencies
It requires `teamnl`, `tcpdump`, `ping`, team kernel support, veth, network namespaces, `team_lib.sh`, and forwarding `lib.sh`.

## Integration points
The script integrates team userspace options through `teamnl`, namespace topology from selftest libs, and packet observation through tcpdump helpers.

## Risks
Packet matching greps tcpdump text for `> ${ip_address}: ICMP`, which may vary between IPv4/IPv6 tcpdump formats. The sender team is recreated for each mode without an explicit per-mode teardown in this file, relying on namespace cleanup.

## Test/build signals
`tests_run` runs `team_test_tx_enablement` and `team_test_rx_enablement`; each mode logs a separate `log_test` result. Missing commands fail via `require_command`.
