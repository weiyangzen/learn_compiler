# Research: sources/linux/tools/testing/selftests/bpf/progs/uprobe_multi_session_recursive.c

## Purpose
This program tests uprobe session behavior for recursive user functions. It records ordered cookies for multiple nested entries and returns.

## Important APIs and Data Structures
Globals `idx_entry`, `idx_return`, `test_uprobe_cookie_entry[6]`, and `test_uprobe_cookie_return[3]` capture recursion order. `check_cookie` uses `bpf_session_cookie`, `bpf_session_is_return`, and `bpf_get_current_pid_tgid`.

## Control Flow
The single session handler filters by pid, determines whether the event is entry or return, reads the session cookie, and stores it in the next entry or return slot. Recursive calls should produce multiple entry records before corresponding returns.

## Dependencies
The source depends on uprobe session support and stable attach cookies.

## Integration Points
Userspace invokes `uprobe_session_recursive` and validates the recorded entry/return cookie sequences.

## Risks
Recursive behavior is sensitive to target function implementation and compiler optimization. Incorrect pid filtering suppresses all records.

## Test/Build Signals
Expected signals are successful attachment and ordered cookie arrays matching the recursive call structure.
