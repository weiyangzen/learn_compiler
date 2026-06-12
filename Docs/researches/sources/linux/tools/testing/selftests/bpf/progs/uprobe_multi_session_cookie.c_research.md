# Research: sources/linux/tools/testing/selftests/bpf/progs/uprobe_multi_session_cookie.c

## Purpose
This selftest verifies session-specific cookies for individual uprobe session attachments. It checks that entry and return events expose the expected cookie values.

## Important APIs and Data Structures
Globals store target pid and per-function cookie results. `check_cookie` uses `bpf_session_cookie`, `bpf_session_is_return`, and `bpf_get_current_pid_tgid`.

## Control Flow
Each of the three session programs calls `check_cookie` with an expected cookie value and result pointer. The helper filters by pid, verifies entry/return state as needed, reads the session cookie, and records success or mismatch.

## Dependencies
The file depends on uprobe session support and BPF helper definitions for session cookies.

## Integration Points
Userspace attaches each section with a configured cookie, invokes the matching function, and reads `test_uprobe_*_result` globals.

## Risks
Cookie values are supplied externally by the attaching harness; a mismatch may indicate test setup error rather than BPF program logic.

## Test/Build Signals
Successful attach plus result globals matching expected cookies are the intended signals.
