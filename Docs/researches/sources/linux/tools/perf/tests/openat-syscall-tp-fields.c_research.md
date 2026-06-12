# Research: sources/linux/tools/perf/tests/openat-syscall-tp-fields.c

## Purpose
This file tests extraction of raw tracepoint fields from `syscalls:sys_enter_openat`. It verifies that the sampled `flags` field matches the flags passed to `openat()`.

## Important APIs/data structures
Important structures include `struct evlist`, `struct evsel`, `struct record_opts`, `struct mmap`, `union perf_event`, and `struct perf_sample`. APIs include `evsel__newtp()`, `evlist__create_maps()`, `evsel__config()`, `evlist__open()`, `evlist__mmap()`, `evlist__enable()`, `perf_mmap__read_event()`, `evsel__parse_sample()`, and `evsel__intval()`.

## Control flow
The test builds an evlist with a raw-sample openat tracepoint, targets the current PID, opens and mmaps the evlist, enables it, and performs one `openat(AT_FDCWD, "/etc/passwd", O_RDONLY | O_DIRECTORY)`. It polls and scans mmap buffers until it finds a sample, parses it, extracts the `flags` field, and compares it with the expected flag value.

## Dependencies
It depends on tracepoint field metadata, perf mmap sampling, tracefs permissions, and the syscall tracepoint being present. Fallback definitions provide `O_DIRECTORY` and `AT_FDCWD` if headers lack them.

## Integration points
This protects the tracepoint field decoder used by scripts and tooling that access named fields from raw tracepoint samples.

## Risks
The chosen flags intentionally cause `/etc/passwd` to be opened as a directory, likely failing the syscall, but the tracepoint still records entry arguments. The loop only polls a few times, so slow or filtered tracepoint delivery may cause failure.

## Test/build signals
Registered as `suite__syscall_openat_tp_fields` with a permissions skip reason. Failures include setup errors, no events after polling, sample parse errors, or a mismatched `flags` value.
