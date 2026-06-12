# Research: sources/linux/tools/testing/selftests/net/drop_monitor_tests.sh

## Purpose
`drop_monitor_tests.sh` validates Linux drop monitor capture for software and hardware drops. It confirms that active drops are visible in `dwdump` pcaps and inactive drops stop appearing.

## Important APIs and Data Structures
The script defines `TESTS` as `sw_drops` and `hw_drops`, netdevsim identifiers under `/sys/bus/netdevsim/`, and command variables `IP`, `TC`, `DEVLINK`, and `NS_EXEC` after namespace creation. Main functions are `setup()`, `cleanup()`, `sw_drops_test()`, and `hw_drops_test()`.

## Control Flow
The main path checks root and required tools, verifies tshark has `net_dm` dissector support, initializes a namespace, and dispatches requested tests. `setup()` loads `netdevsim`, creates the namespace devices, creates a netdevsim device through sysfs, waits for udev, and brings the simulated netdev up. The software test installs a `tc` egress flower drop on a dummy device, generates matching traffic with `mausezahn`, captures software drops with `dwdump -o sw`, then stops traffic and verifies no further matching drops. The hardware test toggles the netdevsim `blackhole_route` devlink trap between `trap` and `drop`, capturing with `dwdump -o hw`.

## Dependencies
Runtime dependencies are root, `ip`, `tc`, `devlink`, `tshark`, `dwdump`, `udevadm`, `timeout`, `mausezahn`, `modprobe`, and `netdevsim`.

## Integration Points
The script integrates kernel drop monitor output with userspace pcap inspection through `dwdump` and `tshark`. It uses `lib.sh` namespace and process cleanup helpers.

## Risks
The test is sensitive to optional tooling, tshark dissector version, module availability, and timing windows during five-second captures. The netdevsim sysfs path and devlink trap names must match the running kernel.

## Test and Build Signals
Missing privileges or tools produce kselftest skips. Success increments `nsuccess` for active and inactive software/hardware checks and exits with `ret=0`. Any failed capture assertion sets `ret=1`.
