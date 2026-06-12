# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/send_signal.c

## Purpose
This test validates BPF signal-sending helpers across tracepoint, software perf, and hardware perf/NMI contexts, including process-directed versus thread-directed and local versus remote target modes.

## Important APIs/data structures
- `sigusr1_received` records signal delivery; handlers either set fixed value `8` or extract `siginfo` payload.
- `test_send_signal_common(struct perf_event_attr *attr, bool signal_thread, bool remote)` coordinates forked child, pipes, skeleton attach, perf event attach, and result waiting.
- Wrappers `test_send_signal_tracepoint()`, `test_send_signal_perf()`, and `test_send_signal_nmi()` provide context-specific triggers.
- Uses `test_send_signal_kern.skel.h`, `read_with_timeout()`, priority changes, and optional perf events.

## Control flow
The common helper creates two pipes, forks a child, installs signal handlers in the child, optionally boosts priority, and synchronizes with the parent. The parent loads the skeleton, attaches either tracepoint programs or perf-event programs, sets BSS fields for signal kind, target PID, current PID, and thread mode, then lets the child proceed. Depending on remote mode, either child or parent activity triggers the BPF program. The parent waits for the child to report signal value `8`, notifies it to exit, cleans up, kills/waits as a safety fallback, and restores priority.

## Dependencies
Requires fork/pipe/signal semantics, generated skeleton, perf software/hardware events for perf/NMI variants, and helper `read_with_timeout`. Hardware perf is skipped for `ENOENT`/`EOPNOTSUPP`.

## Integration points
The BPF program reads BSS fields to decide whether to call process or thread signal helpers and which PID to target. The harness verifies delivery through real Unix signal handlers and interprocess synchronization.

## Risks
Signal and scheduler timing are inherently race-prone; retry loops and priority boosts reduce but do not remove flakiness. Child cleanup uses `SIGKILL` as a final nudge, so pipe/skeleton failures must keep cleanup paths correct.

## Test/build signals
Pass requires each subtest to deliver `SIGUSR1` with observed value `8` within timeout across tracepoint/perf/NMI, thread/process, and local/remote variants; unsupported hardware perf paths skip.
