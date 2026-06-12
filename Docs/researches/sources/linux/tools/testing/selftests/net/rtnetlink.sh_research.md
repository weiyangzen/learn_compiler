# Research: sources/linux/tools/testing/selftests/net/rtnetlink.sh

## Purpose
`rtnetlink.sh` is a broad Linux networking selftest that drives iproute2 operations through rtnetlink and related netlink families. It creates a dummy device, runs a long set of targeted regression tests, and validates that routes, links, neighbors, tunnels, VRFs, FDB entries, IPsec state, and address metadata can be created, queried, changed, and deleted correctly.

## Important APIs and Data Structures
The central test list is `ALL_TESTS`, containing `kci_test_*` shell functions. The harness uses `ret`, `VERBOSE`, `PAUSE`, and `PAUSE_ON_FAIL` for result aggregation and debugging. Helpers include `check_err`, `check_fail`, `run_cmd`, `run_cmd_fail`, `run_cmd_grep`, `run_cmd_grep_fail`, and `end_test`. The reusable test device is `devdummy=test-dummy0`; some tests create temporary namespaces through `setup_ns` from `lib.sh`.

## Control Flow
Startup requires `jq`, root privileges, `ip`, and `tc`. Options can select tests with `-t`, enable verbose output with `-v`, and pause around failures. `kci_test_rtnl` creates the dummy device, iterates through `${TESTS:-$ALL_TESTS}`, and deletes the dummy on completion. Individual tests set local `ret=0`, execute commands through the helpers, and report pass, fail, or skip through `end_test`.

## Dependencies
The script depends on `lib.sh`, iproute2 tools (`ip`, `tc`, `bridge`, optional `ifconfig`), `jq`, `uuidgen`, `sysctl`, `modprobe`, `udevadm`, `ping`, `diff`, debugfs, and kernel support for dummy, bridge, VRF, VXLAN, FOU, MACsec, team, bond, GRE/ERSPAN tunnels, XFRM/IPsec, netdevsim, IPv6 temporary addresses, and rtnetlink protocol fields.

## Integration Points
It integrates with kselftest as a root-only shell test and uses kselftest skip code from `lib.sh`. It exercises kernel rtnetlink paths through iproute2 rather than direct netlink messages. Some subtests intentionally use netdevsim sysfs and XFRM monitor output to validate kernel-to-userspace reporting.

## Risks
The script mutates global networking state, sysctls, XFRM state, debugfs/module state, and network namespaces. Several subtests depend on optional tools or kernel modules and may skip or fail differently across distributions. Timing-sensitive address lifetime and monitor-output checks can be flaky on slow machines. Cleanup failures can leave devices, namespaces, or netdevsim instances behind.

## Test/Build Signals
The test prints per-subtest `PASS`, `FAIL`, or `SKIP` messages and exits nonzero on aggregated failure. Important skip signals include missing root, missing `ip`/`tc`/`jq`, too-old iproute2 subcommands, unavailable kernel modules, missing VRF sysctl, or absent netdevsim/IPsec offload support.
