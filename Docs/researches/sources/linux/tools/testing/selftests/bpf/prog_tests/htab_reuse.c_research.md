# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/htab_reuse.c

## Purpose
Stress-tests hash table element reuse under concurrent lookup/update/delete and verifies locked updates do not expose torn writes.

## Important APIs/Data Structures
Uses `htab_reuse.skel.h`, maps `htab` and `htab_lock_consistency`, `bpf_map_lookup_elem_flags()` with `BPF_F_LOCK`, `bpf_map_update_elem()`, `bpf_map_delete_elem()`, pthreads, pipe-based start synchronization, and large values containing `struct bpf_spin_lock`.

## Control Flow
The basic subtest starts writer threads that update/delete keys and reader threads that locked-lookup one key. The consistency subtest seeds an element, launches locked updaters, delete/recreate updaters, and locked readers together, then readers scan the large array for inconsistent mixed values.

## Dependencies
Requires pthreads, BPF map spin-lock support, generated skeleton, and kernel hash-map concurrency behavior.

## Integration Points
Covers userspace map syscalls racing on BPF hash maps with locked values.

## Risks
Race tests are probabilistic and may not catch every regression. High loop counts increase coverage but can be environment-sensitive. Proper pipe closure is necessary to release all threads.

## Test/Build Signals
Passing signals are successful thread creation/join, no syscall errors causing early stop, and `ctx.torn_write == false` in the consistency test.
