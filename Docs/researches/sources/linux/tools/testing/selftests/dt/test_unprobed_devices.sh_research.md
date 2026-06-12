# Research: sources/linux/tools/testing/selftests/dt/test_unprobed_devices.sh

## Purpose
Reports Devicetree nodes that are available, match a known driver compatible, but are not bound to a driver.

## Important APIs/Data Structures
`/proc/device-tree`, `/sys/devices/*/uevent` `OF_FULLNAME`, `compatible_list`, `compatible_ignore_list`, and `ktap_helpers.sh`.

## Control Flow
The script prints KTAP, skips if `/proc/device-tree` is absent, walks available nodes with `compatible` properties while pruning disabled ancestors, gathers sysfs devices that have both `uevent` OF names and a driver directory, sets the KTAP plan to node count, then passes bound nodes, fails unbound nodes with compatibles in `compatible_list` not ignored, and skips unknown or ignored compatible nodes.

## Dependencies
Requires a Devicetree system, readable procfs/sysfs, generated compatible list, ignore list, and KTAP helper library.

## Integration Points
Connects static DT binding coverage with runtime device-driver binding state.

## Risks
String matching over paths and regex of disabled nodes can be sensitive to special characters. The compatible list may not match the running kernel version. Nodes intentionally left unbound must be in the ignore list.

## Test/Build Signals
KTAP pass/fail/skip per node plus final totals; exit is `KSFT_FAIL` if any expected node is unbound.
