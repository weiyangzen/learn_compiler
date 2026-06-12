# Research: sources/linux/tools/testing/selftests/bpf/progs/uprobe_syscall_executed.c

## Purpose
This program verifies that several user-probe attachment kinds actually execute for the configured process. It covers uprobe, uretprobe, uprobe.multi, uretprobe.multi, uprobe.session, and USDT.

## Important APIs and Data Structures
Globals `executed` and `pid` track whether a handler ran for the target process. Entry points include `test_uprobe`, `test_uretprobe`, `test_uprobe_multi`, `test_uretprobe_multi`, `test_uprobe_session`, and `test_usdt`. The main helper is `bpf_get_current_pid_tgid`.

## Control Flow
Each handler checks the current pid against the configured `pid`. Matching events set `executed`; nonmatching events return without changing it. The handlers are otherwise minimal.

## Dependencies
The file depends on tracing macros, USDT helper headers, and support for all listed user-probe attachment types.

## Integration Points
Userspace chooses one section to attach, sets `pid`, triggers the user-space function or USDT probe, and verifies that `executed` changed.

## Risks
PID setup and target triggering are the main false-negative sources. Session return semantics differ from plain entry/return probes and must be matched by the harness.

## Test/Build Signals
The key runtime signal is `executed != 0` after the selected probe target is invoked by the configured process.
