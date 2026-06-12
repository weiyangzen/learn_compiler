# Research: sources/linux/tools/testing/selftests/landlock/audit.h

## Purpose

This header provides Landlock audit-test utilities for configuring the kernel audit subsystem, filtering audit records, matching expected Landlock audit messages, and cleaning up audit state after tests. It is a header-only helper because the kselftest harness macros and test metadata are used directly by test files.

## Important APIs/Data Structures

- `REGEX_LANDLOCK_PREFIX` is the common regular-expression prefix that captures a Landlock domain ID from audit text.
- `struct audit_filter` stores an audit field type, executable path length, and executable path for filter add/delete operations.
- `struct audit_message` overlays a Netlink header with possible audit payloads: status, features, rule data, errors, or textual data.
- `audit_send()`, `audit_recv()`, and `audit_request()` implement Netlink AUDIT request/reply handling.
- `audit_filter_exe()` and `audit_filter_drop()` add or remove audit exclusion filters for executable path and Landlock domain record filtering.
- `audit_set_status()` enables audit and assigns the current process as audit listener.
- `regex_escape()` escapes regex metacharacters for generated match patterns.
- `audit_match_record()`, `matches_log_domain_allocated()`, and `matches_log_domain_deallocated()` consume audit messages until expected Landlock records are found.
- `audit_count_records()` drains available Landlock access/domain records and counts them.
- `audit_init()`, `audit_init_filter_exe()`, `audit_init_with_exe_filter()`, and `audit_cleanup()` own audit socket lifecycle and filter lifecycle.

## Control Flow

Audit setup opens a raw `NETLINK_AUDIT` socket, enables audit, sets the listener PID, configures a short receive timeout, and drains stale backlog records. Optional executable filtering is then initialized from `/proc/self/exe` or a supplied path and installed as an exclude filter so tests can isolate the records they want.

Record matching compiles a POSIX regex and loops on `audit_recv()`. It skips unrelated Netlink message types, consumes same-type mismatches, and records the last mismatch for diagnostic output when receive eventually times out or fails. When the regex prefix captures a domain ID, the helper parses the hexadecimal capture into a `__u64`.

Domain deallocation matching can temporarily expand the receive timeout because Landlock domain freeing is asynchronous and may be emitted by a kworker after credentials are released. Cleanup removes known filters, clears the audit listener PID, closes the socket, and tolerates partially initialized fixture state by recreating enough context to delete filters.

## Dependencies

The header depends on Linux audit and Netlink UAPI headers, POSIX regex, sockets, timeouts, and kselftest logging/assertion support from `kselftest.h`. It assumes Landlock audit records use textual fields such as `domain=`, `status=allocated`, `status=deallocated`, `denials=`, `exe=`, and `comm=`.

## Integration Points

`audit_test.c` uses this header to set up fixtures, match Landlock access records, verify domain allocation/deallocation records, and adjust audit filters mid-test. The helper also integrates directly with the system audit daemon contract: if another audit listener already owns the audit socket, initialization returns an error that tests report as likely auditd contention.

## Risks

The helpers are sensitive to exact audit text formatting and regex escaping. Stale asynchronous domain deallocation records can interfere with negative assertions, so the matching and counting helpers include comments and behavior to consume or avoid stale records. Audit socket ownership, capabilities, receive timeouts, and global audit filter state make these tests environment-sensitive and potentially disruptive if cleanup fails.

## Test/Build Signals

Successful use requires `CAP_AUDIT_CONTROL` during setup/cleanup and an available audit listener slot. Failures surface as negative errno values from helper calls, regex mismatch diagnostics with the last same-type audit record, `-EAGAIN` for expected no-record cases, or fixture logs indicating audit socket contention or filter cleanup problems.
