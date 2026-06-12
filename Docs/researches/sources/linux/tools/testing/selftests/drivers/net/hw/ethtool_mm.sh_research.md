# Research: sources/linux/tools/testing/selftests/drivers/net/hw/ethtool_mm.sh

## Purpose
validates MAC Merge and frame preemption controls via ethtool, including manual verification, add-frag-size behavior, LLDP interactions, and traffic checks.

## Important APIs/Data Structures
- Functions/classes: `traffic_test`, `manual_with_verification`, `manual_with_verification_h1_to_h2`, `manual_with_verification_h2_to_h1`, `manual_without_verification`, `manual_without_verification_h1_to_h2`, `manual_without_verification_h2_to_h1`, `manual_failed_verification`, `manual_failed_verification_h1_to_h2`, `manual_failed_verification_h2_to_h1`, `smallest_supported_add_frag_size`, `expected_add_frag_size`.
- Declared test cases: `manual_with_verification_h1_to_h2`, `manual_with_verification_h2_to_h1`, `manual_without_verification_h1_to_h2`, `manual_without_verification_h2_to_h1`, `manual_failed_verification_h1_to_h2`, `manual_failed_verification_h2_to_h1`, `lldp`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs traffic_test, manual_with_verification, manual_with_verification_h1_to_h2, manual_with_verification_h2_to_h1, manual_without_verification, manual_without_verification_h1_to_h2, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `source "$lib_dir"/../../../net/forwarding/lib.sh`
- `ip`
- `ethtool`
- `tc`
- `jq`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail. Additional local risks: timing waits may hide races or create flakes; cleanup traps must stay correct to avoid leaked namespaces/devices; JSON output parsing is sensitive to iproute2/kernel field changes.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness. Its `ALL_TESTS` list is the primary runtime dispatch surface.
