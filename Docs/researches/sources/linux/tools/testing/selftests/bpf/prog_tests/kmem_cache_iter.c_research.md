# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/kmem_cache_iter.c

## Purpose
Tests BPF iteration over kernel `kmem_cache` objects, including discovery of the `task_struct` cache, lookup of slab information, and agreement between normal iterator output and open-coded iterator logic.

## Important APIs/Data Structures
Uses `kmem_cache_iter.skel.h`, `struct kmem_cache_result`, `bpf_iter_create`, `bpf_link__fd`, `bpf_map__fd`, `bpf_map_lookup_elem`, and `bpf_prog_test_run_opts`. The reportable data flows through skeleton BSS fields and a result map keyed by cache name.

## Control Flow
`test_kmem_cache_iter()` opens and loads the skeleton, attaches iterator programs, creates an iterator FD, and runs named subtests. The `check_task_struct` path verifies the BPF side saw the task cache; `check_slabinfo` compares cache lookup output; `open_coded_iter` runs a program and compares open-coded iteration counts against the attached iterator counts.

## Dependencies
Depends on libbpf, BTF support, kernel slab cache visibility, and generated iterator BPF programs. It also depends on readable iterator output from the kernel and a stable cache name such as `task_struct`.

## Integration Points
Integrates BPF iterator link creation with the selftest runner through `test_kmem_cache_iter()`. It verifies both iterator attachment and map/BSS communication back to userspace.

## Risks
Kernel slab naming and visibility can vary across configurations. Iterator creation failures may indicate missing kernel support rather than logic regressions in the BPF program.

## Test/Build Signals
Subtests are `check_task_struct`, `check_slabinfo`, and `open_coded_iter`. Passing signals include skeleton load/attach success, iterator FD creation, successful program test-run, found-cache flags, object-size equality, and matching open-coded versus attached iteration counts.
