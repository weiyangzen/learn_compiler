# Research: sources/linux/tools/testing/selftests/net/lib.sh

## Purpose
`lib.sh` is the shared Bash support library for networking selftests. It centralizes kselftest status constants, namespace lifecycle management, polling helpers, command/tool checks, deferred cleanup integration, and common `ip`, `tc`, `bridge`, and `netdevsim` setup/teardown patterns.

## Important APIs/Data Structures
- `ksft_pass`, `ksft_fail`, `ksft_xfail`, `ksft_skip` encode kselftest exit/status values.
- `NS_LIST`, `EXIT_STATUS`, `RET`, and `retmsg` carry global namespace and per-test status state.
- `setup_ns`, `cleanup_ns`, `cleanup_all_ns`, and `in_all_ns` manage generated network namespaces.
- `busywait`, `slowwait`, `busywait_for_counter`, and `slowwait_for_counter` implement retry loops around commands.
- `ret_set_ksft_status`, `check_err`, `check_fail`, `log_test`, `tests_run`, and `xfail*` helpers aggregate and report results.
- `adf_*` helpers add devices, addresses, routes, VLANs, or link state and register inverse cleanup through `defer`.

## Control Flow
The file initializes defaults, sources `lib/sh/defer.sh`, then exposes helper functions to consuming scripts. Test scripts normally call setup helpers, run functions listed in `TESTS` or `ALL_TESTS` through `tests_run`, and finally exit with `EXIT_STATUS`. Cleanup is performed either explicitly through namespace deletion helpers or by deferred commands scoped by `in_defer_scope`.

## Dependencies
The library depends on Bash, `iproute2`, `jq`, `tc`, `bridge`, optional `netdevsim` kernel support, `modprobe`, `udevadm`, and the sibling `lib/sh/defer.sh`. Several helpers assume root privileges and writable sysfs/debugfs entries.

## Integration Points
This file is sourced by many `tools/testing/selftests/net/*.sh` scripts, including the listed `lwt_dst_cache_ref_loop.sh` and `macvlan_mcast_shared_mac.sh`. It also provides Bash-side equivalents of some Python helpers in `lib/py`.

## Risks
Global mutable variables make sourcing order important. Namespace names are stored indirectly via variable names, so name collisions or unquoted caller values can be subtle. Cleanup failures may leave namespaces or simulated devices behind. Helpers use external command output formats, especially JSON from `ip`/`tc` plus `jq`.

## Test/Build Signals
There is no standalone build target for this shell library. Signals are runtime behavior of scripts that source it: TAP-style status output, namespace cleanup success, and correct kselftest exit values.
