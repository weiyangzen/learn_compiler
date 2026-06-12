# Research: sources/linux/tools/testing/selftests/net/mptcp/mptcp_join.sh

## Purpose

`mptcp_join.sh` is the broadest MPTCP path-manager and MP_JOIN selftest harness in this subset. It constructs two network namespaces connected by four veth pairs, runs many MPTCP data-transfer scenarios, mutates path-manager endpoints during live connections, injects packet drops or corruption, and validates kernel counters, socket state, event streams, and file-transfer integrity.

## Important APIs and Data Structures

- Test registry: `all_tests_sorted` maps option letters to ordered test-family functions such as `subflows_tests`, `signal_address_tests`, `remove_tests`, `userspace_tests`, and `endpoint_tests`.
- Runtime state: many global variables parameterize a scenario (`addr_nr_ns1`, `addr_nr_ns2`, `sflags`, `fullmesh`, `speed`, `bind_addr`, `test_linkfail`, `fastclose`, expected counter overrides).
- Namespace setup: `init_partial()` creates `ns1` and `ns2`, four veth pairs, IPv4/IPv6 addresses, default routes from `ns2` toward `ns1`, MPTCP sysctls, and optional checksum mode.
- PM wrappers: `pm_nl_set_limits()`, `pm_nl_add_endpoint()`, `pm_nl_del_endpoint()`, `pm_nl_flush_endpoint()`, `pm_nl_show_endpoints()`, and `pm_nl_change_endpoint()` delegate to `mptcp_lib.sh`, which can use either `pm_nl_ctl` or `ip mptcp`.
- Verification helpers: `chk_join_nr()`, `chk_add_nr()`, `chk_rm_nr()`, `chk_prio_nr()`, `chk_mptcp_info()`, `chk_subflows_total()`, `chk_link_usage()`, and event helpers inspect `nstat`, `ss`, PM event logs, and interface counters.

## Control Flow

The script parses option letters for selected test families, `-c` packet capture, `-C` checksum mode, `-i` `ip mptcp` mode, and optional test IDs or names. If no family is selected, it runs all families in the order listed in `all_tests_sorted`. `reset()` records the previous test's TAP result, initializes or refreshes namespaces, then prints the next test title.

Most scenarios follow a common pattern: configure PM limits/endpoints, call `run_tests()`, then validate expected counters. `run_tests()` optionally creates larger input files for link-failure cases and calls `do_transfer()`. `do_transfer()` starts `mptcp_connect` as listener and connector, waits for the listener port, optionally manipulates endpoints during the live connection via `pm_nl_set_endpoint()`, enforces a timeout, gathers `nstat`, and compares transferred files. Packet capture and stats dumping are conditional debugging aids.

The test families cover no-join baselines, subflow limits, failing subflow attempts, signaled addresses, laminar endpoints, link failure and backup use, ADD_ADDR retransmission timeout, address/subflow removal and flush, post-connect endpoint addition, IPv6 and IPv4-mapped behavior, mixed-family restrictions, backup/fullmesh flag changes, listener ports, bind constraints, syncookies, checksum combinations, `allow_join_initial_addr_port`, fast close, MP_FAIL/RST behavior, userspace PM operations, and endpoint delete/re-add behavior. At the end, failed test IDs are summarized and all accumulated TAP lines are printed.

## Dependencies

- Sources `mptcp_lib.sh` for kselftest constants, output formatting, namespace helpers, PM abstractions, event parsing, timeout handling, and counters.
- Requires compiled helpers `mptcp_connect` and `pm_nl_ctl` unless `-i` chooses `ip mptcp` for PM operations.
- Requires `ip`, `tc`, `ss`, `iptables`, and `ip6tables`; optional `tcpdump` is used with `-c`.
- Reads `/proc/kallsyms` and many `/proc/sys/net/mptcp/*` sysctls to gate features and configure behavior.
- Uses kernel MPTCP MIB counters such as `MPTcpExtMPJoinSynRx`, `MPTcpExtAddAddr`, `MPTcpExtRmAddr`, `MPTcpExtMPPrioTx`, and many fallback/error counters.

## Integration Points

This script is an executable kselftest entry point. It integrates with `mptcp_lib.sh` for shared TAP output and namespace lifecycle, with `pm_nl_ctl.c` for PM netlink commands/events, and with `mptcp_connect` for bidirectional data transfer. Its `-i` path verifies compatibility with the `ip mptcp` userspace interface while keeping the same test logic.

## Risks

- The test matrix is timing-sensitive: background transfers, delayed endpoint manipulation, netem, packet filters, and event polling can be affected by slow kernels or overloaded CI.
- Many checks depend on kernel-version or symbol probes. Backports can make version gates misleading, which the library partly mitigates with feature probes and override environment variables.
- Global shell variables intentionally drive behavior across helpers; adding a scenario without clearing or localizing variables can contaminate later tests.
- Packet-filter rules and BPF bytecode are protocol-offset-sensitive and may skip or fail on tool/kernel variants.
- Some tests are marked flaky where packet corruption and recovery behavior can vary.

## Test and Build Signals

The script returns `0` when all selected non-flaky subtests pass and `1` on failures. It prints TAP through `mptcp_lib_result_print_all_tap()` and a human-readable failure list. Skip signals come from missing MPTCP support, missing tools, missing sysctls, missing kallsyms, or feature gates. No compilation happens in the script itself, but it assumes related C helpers have been built by the selftest build.
