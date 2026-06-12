# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_iter_memcg.c

## Purpose
Tests memory-cgroup statistics queried through a cgroup BPF iterator and reported through a custom data section.

## Important APIs/data structures
Uses `cgroup_iter_memcg.skel.h`, `struct memcg_query`, `bpf_program__attach_iter`, `bpf_iter_create`, `union bpf_iter_link_info`, `mmap`, `memfd_create`, `fallocate`, and file-backed mappings.

## Control flow
The test joins a cgroup, loads the skeleton, attaches a self-only cgroup iterator, then runs subtests that increase anonymous memory, shmem, file-backed memory, and page faults. Each subtest triggers iterator execution by reading from the iterator FD and asserts the corresponding `memcg_query` counter is greater than zero.

## Dependencies
Depends on cgroup helpers, memory cgroup accounting, BPF iterator support, `memfd_create`, tmp file creation under `/tmp`, and mmap/fallocate support.

## Integration points
Validates the link between cgroup iterator execution and memcg accounting state made visible through skeleton data sections.

## Risks
Memory accounting can be affected by kernel config and cgroup setup. The test assumes the created memory pressure is charged to the joined test cgroup before stats are read.

## Test/build signals
Pass signals are successful iterator creation, zero-byte read returning zero, and positive values for `nr_anon_mapped`, `nr_shmem`, `nr_file_pages`, `nr_file_mapped`, and `pgfault` in the relevant subtests.
