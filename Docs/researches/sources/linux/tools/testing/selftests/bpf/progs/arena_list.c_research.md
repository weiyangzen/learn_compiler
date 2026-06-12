# Research: sources/linux/tools/testing/selftests/bpf/progs/arena_list.c

## Purpose
Tests arena-backed linked-list allocation, insertion, deletion, summing, and optional non-sleepable RCU-protected traversal.

## Important APIs/Data Structures
Defines a mmapable arena map, `struct elem` with `arena_list_node`, arena globals `list_head`, `arena_sum`, `test_val`, and `global_head`, plus normal globals `list_sum`, `cnt`, `skip`, `nonsleepable`, and `zero`.

## Control Flow
`arena_list_add()` initializes the global head, allocates `cnt` arena elements, increments `test_val`, accumulates `arena_sum`, and adds nodes to the head. `arena_list_del()` optionally enters RCU read-side critical section, iterates the list, sums values, deletes nodes, frees them, and records `list_sum`.

## Dependencies
Depends on `bpf_experimental.h`, `bpf_arena_alloc.h`, `bpf_arena_list.h`, address-space cast support, and ksyms `bpf_rcu_read_lock`/`bpf_rcu_read_unlock`.

## Integration Points
Integrates arena allocation/list utilities with syscall BPF program execution and userspace-visible result globals.

## Risks
Unsupported address-space casts cause skip behavior. RCU mode changes context constraints and can expose verifier restrictions around sleepability and freeing.

## Test/Build Signals
Success is loadable programs, `skip == false` on supported targets, correct list sum and arena sum after add/delete, and no verifier rejection in optional non-sleepable mode.
