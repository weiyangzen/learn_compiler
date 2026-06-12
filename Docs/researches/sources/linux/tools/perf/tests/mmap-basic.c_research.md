# Research: sources/linux/tools/perf/tests/mmap-basic.c

## Purpose
This file tests perf mmap reading in two areas: reading tracepoint samples from mmap buffers and reading hardware counters from user space through mapped perf pages.

## Important APIs/data structures
Important objects include `struct evlist`, `struct evsel`, `struct perf_thread_map`, `struct perf_cpu_map`, `struct perf_event_mmap_page`, `struct perf_counts_values`, and `struct perf_sample`. Key APIs include `evsel__newtp()`, `evsel__open()`, `evlist__mmap()`, `perf_mmap__read_event()`, `evlist__parse_sample()`, `evlist__id2evsel()`, `perf_evsel__open()`, `perf_evsel__mmap()`, `perf_evsel__mmap_base()`, and `perf_evsel__read()`.

## Control flow
`test__basic_mmap()` binds the process to one online CPU, creates tracepoint events for `getsid`, `getppid`, and `getpgid`, mmaps them, invokes each syscall a random number of times, reads mmap samples, maps sample IDs back to evsels, and verifies counts match. The user-read helpers optionally write PMU `rdpmc` sysfs controls, open hardware instruction or cycle events, mmap the evsel, validate user-read capability fields, read counts around increasing busy loops, and restore PMU state.

## Dependencies
The test depends on tracepoint availability, perf_event permissions, CPU affinity, sysfs PMU `rdpmc` control when writable, hardware PMU support, architecture support for user counter reads, and mmap support.

## Integration points
`suite__basic_mmap` contains the basic sample-mmap test and four exclusive user-space counter read/disable cases. It protects perf's low-level mmap read interface and mapped counter read behavior.

## Risks
Several paths are host-sensitive. Permission failures can become skips, but unexpected mmap, affinity, PMU capability, or counter monotonicity failures are real failures. The syscall sample test expects exact event counts and can be sensitive to tracepoint configuration and buffering.

## Test/build signals
Tracepoint open failures mention `perf_event_paranoid` and may skip. User-read tests skip on open failures but fail on inconsistent mmap-page capability fields, missing counter index, narrow PMC width, zero reads when supported, or non-monotonic loop counts.
