# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/stacktrace_map_raw_tp.c

## Purpose
This file tests stack trace map collection when the same BPF object is loaded as a raw tracepoint program. It validates key agreement between stack ID and stack maps after attaching to `sched_switch`.

## Important APIs/data structures
The test loads `./stacktrace_map.bpf.o` with `BPF_PROG_TYPE_RAW_TRACEPOINT`, finds program `oncpu`, attaches it to raw tracepoint `sched_switch`, and locates maps by name with `bpf_find_map`. Key maps are `control_map`, `stackid_hmap`, and `stackmap`.

## Control flow
`test_stacktrace_map_raw_tp()` loads the object, finds and attaches the program, resolves map FDs, sleeps for sample collection, disables collection through `control_map`, and compares key sets between `stackid_hmap` and `stackmap` in both directions before closing the link and object.

## Dependencies
Dependencies include the compiled `stacktrace_map.bpf.o` object, raw tracepoint support, `sched_switch`, and helper functions from `test_progs.h`.

## Integration points
The file integrates raw tracepoint loading through generic libbpf object APIs rather than a generated skeleton, while reusing the same BPF object and map names as the skeleton-based stacktrace map test.

## Risks
The object path is hard-coded relative to the selftest runtime directory. The one-second sample window assumes scheduler activity. Missing map names or program name drift will fail lookup.

## Test/build signals
Passing signals are successful raw tracepoint load and attach, valid map FDs, and matching map key sets. Cleanup should destroy the link and close the object.
