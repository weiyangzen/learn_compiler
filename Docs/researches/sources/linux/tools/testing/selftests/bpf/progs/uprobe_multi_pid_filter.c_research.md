# Research: sources/linux/tools/testing/selftests/bpf/progs/uprobe_multi_pid_filter.c

## Purpose
This program validates PID filtering for multi-uprobe attachments. It distinguishes events from the expected process and updates separate counters for multiple handlers.

## Important APIs and Data Structures
Globals hold the configured pid and per-handler results. `update_pid` records or filters the current pid using `bpf_get_current_pid_tgid`. The handlers `uprobe_multi_0`, `_1`, and `_2` attach through `uprobe.multi` sections.

## Control Flow
On probe entry, each handler checks the current pid. Matching events update that handler's result, while nonmatching events return without recording a hit.

## Dependencies
The file depends on `vmlinux.h`, BPF helper declarations, and multi-uprobe attachment support.

## Integration Points
Userspace configures the target pid, attaches handlers, invokes probed functions from target and possibly nontarget processes, and reads the counters.

## Risks
PID namespace differences or running the trigger in a helper process can produce unexpected filtering results.

## Test/Build Signals
Correct behavior is successful attachment and hits only for the configured pid.
