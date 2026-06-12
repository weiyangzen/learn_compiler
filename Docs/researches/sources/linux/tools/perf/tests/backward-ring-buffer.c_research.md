# Research: sources/linux/tools/perf/tests/backward-ring-buffer.c

## Purpose
This test verifies reading overwrite/backward perf ring buffers, where data is written from the end toward the beginning.

## Important APIs and Data Structures
The test uses `evlist`, `evsel`, `record_opts`, `parse_events`, `evlist__mmap`, `perf_mmap__read_init`, `perf_mmap__read_event`, and `perf_mmap__read_done`. `NR_ITERS` controls the number of `prctl(PR_SET_NAME)` events generated.

## Control flow
The test creates an evlist for the current process, parses `syscalls:sys_enter_prctl/overwrite/`, configures and opens it, then runs `do_test` with a large mmap and later a one-page mmap. `do_test` enables events, runs the workload, disables events, and counts sample and comm records.

## Dependencies
It depends on syscall tracepoint access, perf mmap internals, parse-events support, and permissions sufficient to open the tracepoint.

## Integration points
Registered as `DEFINE_SUITE("Read backward ring buffer", backward_ring_buffer)`. It is included in the generic test list in `builtin-test.c`.

## Risks
The second pass reuses counters without resetting them, so the final assertion only gates the first pass strictly. Tracepoint parsing or event opening may skip on systems without permissions. The test expects only sample and comm records.

## Test and Build Signals
Runtime signal is `perf test "Read backward ring buffer"` returning `Ok` or `Skip` when tracepoints are inaccessible.
