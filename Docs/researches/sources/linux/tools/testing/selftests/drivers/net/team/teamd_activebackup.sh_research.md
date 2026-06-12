# Research: sources/linux/tools/testing/selftests/drivers/net/team/teamd_activebackup.sh

## Purpose
Validates that `teamd` active-backup runner can select and switch active ports while traffic only uses the selected member link.

## Important APIs/Data Structures
`teamd`, `teamdctl state item set/get runner.active_port`, `setup_ns`, `ip netns`, `ping`, `iperf3`, tcpdump helpers from `team_lib.sh`, and kselftest `require_command`/`tests_run`.

## Control Flow
The script optionally switches to IPv4 mode, creates two namespaces connected by two veth pairs, writes temporary `teamd` JSON configs for `test_team1` and `test_team2`, starts teamd in both namespaces, assigns addresses, and confirms connectivity. The test starts continuous TCP traffic, confirms the receiving team sees packets, selects `eth1` as active on both sides, verifies `eth0` stops and `eth1` receives, then switches to `eth0` and verifies the inverse.

## Dependencies
Requires root, `teamd`, `teamdctl`, `teamnl` through the shared library, `iperf3`, `tcpdump`, veth, team driver, and net kselftest libraries.

## Integration Points
Combines user-space teamd policy control with kernel team data path behavior, using the shared team library for traffic verification.

## Risks
Teamd process lookup uses `pgrep -f` on temp config paths and may match unexpectedly. Cleanup must handle both graceful `teamd -k` and SIGKILL paths. Packet capture timing and active-port convergence are timing-sensitive.

## Test/Build Signals
A passing run logs `teamd active backup runner test`; any failed command or unexpected packet placement updates `EXIT_STATUS`.
