# Research: sources/linux/tools/testing/selftests/net/mptcp/mptcp_sockopt.sh

## Purpose

`mptcp_sockopt.sh` is the shell harness for MPTCP socket-option and TCP_INQ selftests. It creates a multi-interface two-namespace topology, verifies MPTCP-marked traffic and file transfer, runs the `mptcp_sockopt` C helper for IPv4/IPv6 `SOL_MPTCP` checks, and runs the `mptcp_inq` C helper for `TCP_INQ` cmsg/ioctl checks.

## Important APIs and Data Structures

- Options: `-i` switches PM operations from `pm_nl_ctl` to `ip mptcp`; `-h` prints usage.
- Namespace state: `ns1`, `ns2`, and `ns_sbox`; `ns_sbox` is used for loopback C helper tests.
- Temporary files: `sin`, `sout`, `cin`, and `cout` carry transfer input/output.
- `add_mark_rules()` installs iptables and ip6tables rules that require outbound TCP packets to carry expected socket marks.
- `do_transfer()` drives `mptcp_connect` in listener and connector namespaces with cmsg options including `TIMESTAMPNS` and conditionally `TCPINQ`.
- `do_mptcp_sockopt_tests()` and `do_tcpinq_tests()` invoke compiled C helpers and map results to TAP.

## Control Flow

After sourcing `mptcp_lib.sh`, the script checks MPTCP, kallsyms, `ip`, and iptables tools. `init()` creates three namespaces; four veth pairs connect `ns1` and `ns2`; both sides receive IPv4/IPv6 addresses, default routes, and signal endpoints; PM limits are set to `8 8`; and mark-enforcing firewall rules are installed.

The main sequence creates one small client file and one server file, runs IPv4 and IPv6 transfer tests from `ns2` to `ns1`, then runs `mptcp_sockopt` in `ns_sbox` for v4/v6 if `mptcp_diag_fill_info` exists. Finally it runs `mptcp_inq` variants when `mptcp_ioctl` is present: TCP transmitter, TCP receiver, IPv6 variants, and a TCP/TCP fallback combination.

## Dependencies

- Sources `mptcp_lib.sh`.
- Requires `mptcp_connect`, `mptcp_sockopt`, `mptcp_inq`, and PM control via `pm_nl_ctl` or `ip mptcp`.
- Requires `ip`, `iptables`, `ip6tables`, and kernel MPTCP support.
- Feature gates use kallsyms symbols `mptcp_diag_fill_info` and `mptcp_ioctl`.

## Integration Points

This is the integration layer between C helper binaries and the kselftest shell/TAP framework. It also verifies that MPTCP socket marks are propagated to packets by using iptables counters. Its PM setup uses the shared library wrappers, so the same test can validate both legacy helper and `ip mptcp` control paths.

## Risks

- Mark checks depend on firewall rule behavior and packet traversal; nft-backed iptables variants may differ.
- The transfer and helper tests rely on timing, namespace isolation, and fixed helper ports.
- Missing kallsyms support causes skips; `SELFTESTS_MPTCP_LIB_EXPECT_ALL_FEATURES=1` turns some skips into failures.
- The script accepts broad unquoted shell expansion in older style, noted by its shellcheck suppression.

## Test and Build Signals

A successful run exits with `0` and prints TAP entries for transfers, mark checks, sockopt v4/v6, and TCP_INQ variants. Transfer failures include `ss` and `nstat` diagnostics from both namespaces. Helper build failures surface as command-not-found or nonzero subtest failures.
