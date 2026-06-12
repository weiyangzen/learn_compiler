# Research: sources/linux/tools/testing/selftests/net/mptcp/pm_netlink.sh

## Purpose

`pm_netlink.sh` validates MPTCP path-manager endpoint and limit netlink operations. It checks default dumps, endpoint add/get/delete/flush behavior, ID allocation and wraparound, hard endpoint/limit bounds, flag changes, and output compatibility between `pm_nl_ctl` and `ip mptcp`.

## Important APIs and Data Structures

- Options: `-i` enables `ip mptcp` mode through `mptcp_lib_set_ip_mptcp()`.
- `format_limits()` and `format_endpoints()` normalize expected output for the active PM backend.
- Command wrappers (`get_limits`, `add_endpoint`, `del_endpoint`, `flush_endpoint`, `show_endpoints`, `change_endpoint`) call shared PM library functions in namespace `ns1`.
- `check()` runs a command, compares exact stdout with the expected string, and records TAP pass/fail.

## Control Flow

The script sets up one namespace with MPTCP enabled, then executes a linear sequence of checks. It begins with empty default endpoint output and optionally default limits. It adds endpoints with simple, subflow, signal, backup, and device flags; deletes endpoints; verifies duplicate-address rejection; tests automatic ID increments and the hard address limit; exercises explicit IDs including high values and wraparound; flushes endpoints; optionally verifies unknown-flag ignoring for `pm_nl_ctl`; tests invalid limit settings; sets valid limits; and changes endpoint flags through backup, nobackup, fullmesh, nofullmesh, and combined backup/fullmesh cases when supported.

## Dependencies

- Sources `mptcp_lib.sh`.
- Requires kernel MPTCP support and `ip`.
- Uses `pm_nl_ctl` by default, or `ip -n <ns> mptcp ...` under `-i`.
- Uses exact command output as the oracle, so formatting helpers are central to compatibility.

## Integration Points

This script is the focused PM netlink API regression test. It directly exercises the same PM control paths that larger transfer tests use indirectly. It also validates `mptcp_lib.sh`'s formatting and backend abstraction for endpoint commands.

## Risks

- Exact string comparisons are sensitive to output ordering, spacing, and backend formatting changes.
- Some behavior differs intentionally between `pm_nl_ctl` and `ip mptcp`, such as support for the synthetic `unknown` flag.
- Default limit checks are conditional because defaults may differ or be unavailable depending on feature expectations.
- The hard-coded ID and limit expectations assume current kernel PM endpoint constraints.

## Test and Build Signals

Pass/fail is reported per operation via TAP. Nonzero command return codes are expected for some negative tests and are passed to `check()` as `exp_error=1`. Missing MPTCP or `ip` support causes kselftest skip. A failing exact output comparison marks the overall script as `KSFT_FAIL`.
