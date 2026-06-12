# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/htab_update.c

## Purpose
Tests hash-table update reentrancy protection and concurrent update robustness.

## Important APIs/Data Structures
Uses `htab_update.skel.h`, map `htab`, BPF program `bpf_obj_free_fields`, BSS fields `pid` and `update_err`, pthread workers pinned to CPU 0, and `bpf_map_update_elem()`.

## Control Flow
The reentry subtest enables the relevant program, loads/attaches it, inserts an initial element, then replaces it so freeing the old value triggers a nested update from BPF; it expects `-EDEADLK` recorded. The concurrent subtest loads the skeleton and starts four threads repeatedly updating key 0.

## Dependencies
Requires BPF object field freeing hooks, fentry attachment for `bpf_obj_free_fields`, pthreads, and generated skeleton.

## Integration Points
Exercises map update internals, BPF-triggered nested map operations, and userspace concurrent map syscalls.

## Risks
The reentry path depends on freeing an old value, so the first insert intentionally does not trigger it. Concurrent coverage is stress-based and may miss rare races.

## Test/Build Signals
Passing signals include `update_err == -EDEADLK` and all concurrent update threads returning NULL without update errors.
