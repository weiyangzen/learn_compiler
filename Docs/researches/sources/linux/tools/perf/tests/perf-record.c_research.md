# Research: sources/linux/tools/perf/tests/perf-record.c

## Purpose
Integration-tests `PERF_RECORD_*` event generation and parsed `perf_sample` fields while recording a controlled `sleep 1` workload.

## Important APIs/Data Structures
Core helpers include `sched__get_first_possible_cpu()` and `test__PERF_RECORD()`. It drives `evlist__prepare_workload()`, `evlist__config()`, `evlist__open()`, `evlist__mmap()`, `evlist__enable()`, `evlist__start_workload()`, `perf_mmap__read_event()`, and `evlist__parse_sample()`.

## Control Flow
The test creates a dummy or default evlist, forks a sleep workload, restricts it to one CPU, opens and mmaps perf fds, starts recording, and reads mmap ring buffers until it observes exit or times out. It validates monotonic sample time, expected CPU, pid/tid, command name, and mmap records for the command/coreutils, libc, loader, and vdso.

## Dependencies
Requires perf_event_open permissions, scheduler affinity calls, mmap ring-buffer support, and common userspace DSOs. It may skip on `-EACCES`.

## Integration Points
Registered manually through `suite__PERF_RECORD` with a permission reason. It exercises a broad slice of record setup and event parsing that command-line shell tests rely on indirectly.

## Risks
Environment variability is high: permissions, coreutils layout, libc/loader naming, CPU affinity, and low event volume can affect results. The loop waits up to five seconds for exit events.

## Test/Build Signals
`TEST_OK` requires no parse errors, no validation errors, and expected records. Permission failures skip; other negative errors or accumulated mismatches fail.
