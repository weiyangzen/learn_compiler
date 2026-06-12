# Research: sources/linux/tools/testing/selftests/net/vrf_strict_mode_test.sh

## Purpose
`vrf_strict_mode_test.sh` validates the `net.vrf.strict_mode` sysctl. It checks default values, enabling/disabling behavior, duplicate VRF table restrictions, and independence between the init namespace and a test namespace.

## Important APIs/Data Structures
Key helpers are `ip_expand_args`, `vrf_count`, `count_vrf_by_table_id`, `add_vrf`, `add_vrf_and_check`, `add_vrf_and_check_fail`, `del_vrf_and_check`, `config_vrf_and_check`, `read_strict_mode`, `set_strict_mode`, enable/disable wrappers, and test sections for `init`, `testns`, and `mix`. `INIT_NETNS_NAME` abstracts the root namespace.

## Control Flow
The script checks root, `ip`, VRF module/sysctl availability, cleans previous state, creates a test namespace, and runs selected test sections. The init section enables strict mode and verifies duplicate table IDs are rejected. The test namespace section verifies strict mode can be enabled before adding VRFs and that disabling permits duplicates. The mix section confirms sysctl state is namespace-scoped and repeated enable/disable operations behave consistently.

## Dependencies
Requires root privileges, `ip`, `modprobe vrf`, `/proc/sys/net/vrf/strict_mode`, network namespaces, and `lib.sh` for setup and kselftest skip code.

## Integration Points
This is a standalone VRF selftest that still uses `setup_ns` from `lib.sh`. It exercises kernel VRF sysctl semantics rather than data-plane forwarding.

## Risks
The script mutates strict mode and VRF devices in the init namespace, so cleanup must run to restore state. It assumes `ip link add ... type vrf table ...` returns exit code 2 for duplicate table failures. The support-check function is defined after option parsing but before use in tests, which is valid for shell function lookup at call time.

## Test/Build Signals
Sections print `TEST SECTION` banners and individual `TEST` lines. Root/tool/sysctl absence produces kselftest skip. Final output includes pass/fail counts and exits with `ret`.
