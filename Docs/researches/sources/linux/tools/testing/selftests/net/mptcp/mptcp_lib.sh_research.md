# Research: sources/linux/tools/testing/selftests/net/mptcp/mptcp_lib.sh

## Purpose

`mptcp_lib.sh` is the shared shell library for MPTCP selftests. It centralizes kselftest status constants, colored output, TAP result aggregation, feature probing, namespace lifecycle, timeout handling, counter collection, file-transfer checks, PM netlink abstraction, and event parsing.

## Important APIs and Data Structures

- Constants: `KSFT_PASS`, `KSFT_FAIL`, `KSFT_SKIP`, exported MPTCP event IDs, and address-family values.
- TAP state: `MPTCP_LIB_SUBTESTS`, `MPTCP_LIB_SUBTESTS_DUPLICATED`, `MPTCP_LIB_SUBTEST_FLAKY`, `MPTCP_LIB_TEST_COUNTER`, and timestamp tracking.
- Feature gates: `mptcp_lib_check_mptcp()`, `mptcp_lib_check_kallsyms()`, `mptcp_lib_kallsyms_has()`, `mptcp_lib_kversion_ge()`, and `mptcp_lib_expect_all_features()`.
- Process and timeout helpers: `mptcp_lib_wait_timeout()`, `mptcp_lib_kill_wait()`, `mptcp_lib_pid_list_children()`, and `mptcp_lib_kill_group_wait()`.
- Counter and transfer helpers: `mptcp_lib_nstat_init()`, `mptcp_lib_nstat_get()`, `mptcp_lib_get_counter()`, `mptcp_lib_make_file()`, and `mptcp_lib_check_transfer()`.
- PM wrappers: `mptcp_lib_pm_nl_*` functions switch between `ip -n ... mptcp ...` and `./pm_nl_ctl` depending on `mptcp_lib_set_ip_mptcp()`.

## Control Flow

Consumers source the file, then call feature/tool checks and namespace setup. Test bodies use print/result helpers to report each subtest; result lines are accumulated and emitted once by `mptcp_lib_result_print_all_tap()`. Namespace initialization delegates to the parent `../lib.sh` `setup_ns()` helper, then enables `net.mptcp.enabled=1` in each namespace. Cleanup removes namespaces and temporary `nstat` files.

For counters, tests initialize per-namespace nstat history, run traffic, snapshot counters, and query named MIB values through `mptcp_lib_get_counter()`. For events, `mptcp_lib_events()` starts `./pm_nl_ctl events` in a namespace and stores stderr output in a file; later helpers extract fields by event type and optional address filters. PM endpoint formatting abstracts the different output formats between `ip mptcp` and `pm_nl_ctl`.

## Dependencies

- Sources `../lib.sh` for generic selftest namespace helpers such as `setup_ns`, `cleanup_ns`, and `wait_local_port_listen`.
- Uses common Linux networking tools: `ip`, `tc`, `ss`, `iptables`, `ip6tables`, `nstat`, `ps`, `awk`, `grep`, `sed`, and `dd`.
- Reads `/proc/sys/net/mptcp/enabled`, `/proc/kallsyms`, and namespace-local MPTCP sysctls.
- Depends on `pm_nl_ctl` for event capture and PM operations when not using `ip mptcp`.

## Integration Points

Every shell script in this subset sources this library. `mptcp_join.sh`, `mptcp_sockopt.sh`, `pm_netlink.sh`, `simult_flows.sh`, and `userspace_pm.sh` all rely on its constants, TAP output, namespace management, PM wrappers, and counter/event helpers. The library is therefore the compatibility layer between test scripts, older helper binaries, newer `ip mptcp` commands, and kselftest output expectations.

## Risks

- Many functions assume Bash and Linux-specific tools; portability outside kselftest Linux environments is intentionally low.
- `mptcp_lib_kversion_ge()` is explicitly discouraged because backports can invalidate version assumptions.
- Missing or renamed MIB counters can lead to skips or failures depending on `SELFTESTS_MPTCP_LIB_EXPECT_ALL_FEATURES`.
- PM output formatting must stay in sync with both `ip mptcp` and `pm_nl_ctl`; mismatches can break string-based assertions.
- Global variables are part of the API, so accidental mutation by a test script can affect later reporting.

## Test and Build Signals

This file is not built directly. Runtime health is visible through consistent TAP output, correct skip/fail behavior, and successful consumers. Environment variables such as `SELFTESTS_MPTCP_LIB_COLOR_FORCE`, `NO_COLOR`, `SELFTESTS_MPTCP_LIB_OVERRIDE_FLAKY`, `SELFTESTS_MPTCP_LIB_EXPECT_ALL_FEATURES`, and `SELFTESTS_MPTCP_LIB_NO_TAP` alter reporting and gating.
