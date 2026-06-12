# Research: sources/linux/tools/testing/selftests/bpf/progs/uprobe_multi_session_single.c

## Purpose
This program verifies that multiple uprobe session programs can attach to the same single user function and independently record hits.

## Important APIs and Data Structures
`uprobe_session_result[3]` stores results for three handlers, and `pid` filters events. The shared `uprobe_multi_check` uses `bpf_get_current_pid_tgid`.

## Control Flow
Handlers `uprobe_0`, `uprobe_1`, and `uprobe_2` all attach to `uprobe_multi_func_1`. Each calls the shared checker with a distinct index and updates its result slot if the pid matches.

## Dependencies
The file uses uprobe session section syntax and BPF tracing/helper headers.

## Integration Points
Userspace attaches all three handlers to the same function, triggers that function, and verifies all three slots were updated.

## Risks
A link setup failure for one consumer can look like a program logic failure. PID setup remains a common false-negative source.

## Test/Build Signals
Successful attach and three updated result slots are expected.
