# Research: sources/linux/tools/testing/selftests/drivers/net/hw/loopback.sh

## Purpose
tests hardware loopback behavior using paired interfaces, traffic control helpers, and forwarding-library topology setup.

## Important APIs/Data Structures
- Functions/classes: `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `loopback_test`, `setup_prepare`, `cleanup`.
- Declared test cases: `loopback_test`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs h1_create, h1_destroy, h2_create, h2_destroy, loopback_test, setup_prepare, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `source "$lib_dir"/../../../net/forwarding/tc_common.sh`
- `source "$lib_dir"/../../../net/forwarding/lib.sh`
- `ip`
- `ethtool`
- `tc`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail. Additional local risks: cleanup traps must stay correct to avoid leaked namespaces/devices.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness. Its `ALL_TESTS` list is the primary runtime dispatch surface.
