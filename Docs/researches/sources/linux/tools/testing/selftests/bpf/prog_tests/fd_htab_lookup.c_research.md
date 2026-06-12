# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/fd_htab_lookup.c

## Purpose
Stress-tests concurrent file-descriptor hash table lookup/update behavior through a BPF map and userspace threads.

## Important APIs/data structures
Uses `fd_htab_lookup` skeleton, `pthread` workers, `struct htab_op_ctx`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, and environment-variable helpers for iteration counts.

## Control flow
The test sets up a hash map with file-descriptor-like values, starts lookup and update threads, repeatedly mutates entries while lookups occur, joins threads, and reports encoded errors with `ERR_TO_RETVAL`.

## Dependencies
Requires pthreads, generated skeleton, BPF hash map support, and sufficient file descriptors for the workload.

## Integration points
Combines userspace map syscall concurrency with BPF-side or kernel map reference behavior.

## Risks
Stress intensity may vary through environment variables, affecting runtime and flake surface.

## Test/build signals
Success is all worker threads returning success and no lookup/update syscall errors.
