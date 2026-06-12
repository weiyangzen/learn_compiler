# Research: sources/linux/tools/testing/selftests/bpf/cgroup_iter_memcg.h

## Purpose
Defines a shared query structure for cgroup memory iterator tests.

## Important APIs/data structures
`struct memcg_query` carries selected memcg counters: `nr_anon_mapped`, `nr_shmem`, `nr_file_pages`, `nr_file_mapped`, and `pgfault`.

## Control flow
Header only; no executable flow.

## Dependencies
Uses basic C types from includers.

## Integration points
Shared between user-space tests and BPF programs that exchange memory-cgroup iterator query data.

## Risks
Layout and field order must remain synchronized between producer and consumer code; field changes are ABI changes for the test.

## Test/build signals
Compile success and matching struct layout across user and BPF objects.
