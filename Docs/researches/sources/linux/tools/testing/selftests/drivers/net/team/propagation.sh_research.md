# Research: sources/linux/tools/testing/selftests/drivers/net/team/propagation.sh

## Purpose
Regression probes for team-driver feature and flag propagation to lower devices, covering LRO and promiscuous-mode scenarios reported on netdev.

## Important APIs/Data Structures
`modprobe netdevsim`, `/sys/bus/netdevsim/new_device`, `/sys/bus/netdevsim/del_device`, `ip link`, `ethtool -K`, macvlan creation, and shell `trap` cleanup.

## Control Flow
A random netdevsim instance ID is chosen and created. `team_lro` enslaves the netdevsim netdev to a team and toggles team LRO off. `team_promisc` sets the team promiscuous before enslaving a dummy device. `team_change_flags` enslaves a dummy first, brings the team up, enables promiscuous mode, and creates a macvlan to exercise L2 address list handling. Cleanup removes links and deletes the netdevsim device.

## Dependencies
Requires root, `netdevsim`, dummy and team link types, `ethtool`, `udevadm`, macvlan support, and writable sysfs under `/sys/bus/netdevsim`.

## Integration Points
Directly targets team lower-device propagation code paths and netdevsim feature advertisement used by networking selftests.

## Risks
The script uses `set -e`, so any unsupported operation aborts the whole run. A failed netdevsim create can leave later `find` or sysfs operations brittle. It assumes one net device appears below the chosen netdevsim sysfs directory.

## Test/Build Signals
No TAP plan is printed; successful completion is the signal. Kernel warnings, command failures, or leaked links indicate regressions.
