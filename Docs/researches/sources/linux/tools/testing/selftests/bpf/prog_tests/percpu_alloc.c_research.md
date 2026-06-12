# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/percpu_alloc.c

## Purpose
Tests per-CPU allocation behavior for array maps, sleepable programs, cgroup local storage, failure cases, and user API flags for selecting one CPU versus all CPUs.

## Important APIs/data structures
Uses `percpu_alloc_array.skel.h`, `percpu_alloc_cgrp_local_storage.skel.h`, `percpu_alloc_fail.skel.h`, cgroup helpers, `BPF_F_CPU`, `BPF_F_ALL_CPUS`, `bpf_map_lookup_elem_flags`, libbpf map wrappers, and batch update/lookup APIs.

## Control flow
Runtime allocation tests selectively autoload programs, set pid and CPU count, attach, test-run, and verify BSS fields `cpu0_field_d` and `sum_field_c`. Cgroup local storage joins `/percpu_alloc`. Failure tests delegate to `RUN_TESTS(percpu_alloc_fail)`. CPU-flag tests create or configure percpu maps, reject invalid flag combinations and out-of-range CPU indexes, then update and look up values for each CPU; batch paths are tested where supported. Non-percpu array/hash maps verify CPU flags are rejected.

## Dependencies
Requires per-CPU allocation support, cgroup environment helpers, generated skeletons, and batch map operations.

## Integration points
Covers both BPF-side per-CPU allocation semantics and userspace map syscall/libbpf flag handling.

## Risks
The CPU flag tests scale with possible CPU count and allocate buffers sized by entries times CPUs. Cgroup storage cleanup must detach and clean the cgroup environment even on failures.

## Test/build signals
Passing signals include expected BSS field values for allocation tests, expected verifier failures, correct `-ERANGE`/error returns for invalid flags, and correct per-CPU value placement for single-CPU and all-CPU operations.
