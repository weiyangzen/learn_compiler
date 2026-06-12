# Research: sources/linux/tools/testing/selftests/drivers/net/team/transmit_failover.sh

## Purpose
Checks team-driver transmit failover controlled directly through the per-port `enabled` option, without using `teamd`.

## Important APIs/Data Structures
`setup_team`, `teamnl setoption/getoption enabled --port=...`, `iperf3`, tcpdump helpers, and kselftest command gating.

## Control Flow
Two namespaces and two veth links are created. The receiver team is configured in round-robin mode. For each sender mode `broadcast`, `roundrobin`, and `random`, the sender team is rebuilt, continuous TCP traffic starts, both links are expected to receive, `eth1` is disabled and expected to stop receiving, then `eth1` is re-enabled and both links should carry traffic again.

## Dependencies
Requires team driver, `teamnl`, `iperf3`, `tcpdump`, veth, namespace support, and the shared `team_lib.sh` helpers.

## Integration Points
Targets kernel team transmit path behavior for modes where toggling `enabled` alone should be enough; explicitly excludes activebackup and loadbalance because their policy is more complex.

## Risks
Random and round-robin traffic distribution must produce packets on both links within capture windows. Slow convergence of `teamnl getoption` can cause flakes despite `slowwait`.

## Test/Build Signals
Each mode emits a `Failover of '<mode>' test` result; nonzero `EXIT_STATUS` signals command or traffic-placement failure.
