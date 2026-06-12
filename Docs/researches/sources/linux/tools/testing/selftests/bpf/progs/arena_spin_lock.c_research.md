# Research: sources/linux/tools/testing/selftests/bpf/progs/arena_spin_lock.c

## Purpose
Tests an arena-resident spinlock implementation with IRQ-save/restore semantics inside a TC program.

## Important APIs/Data Structures
Defines a mmapable arena map, arena spinlock `lock`, globals `cs_count`, `test_skip`, `counter`, and `limit`. Uses `arena_spin_lock_irqsave`, `arena_spin_unlock_irqrestore`, and `bpf_repeat`.

## Control Flow
`prog()` attempts to acquire the arena spinlock, updates `test_skip` if lock support is unavailable, increments `counter` until `limit`, burns configurable critical-section work via `bpf_repeat(cs_count)`, releases the lock, and returns status.

## Dependencies
Depends on `vmlinux.h`, BPF helper/tracing headers, `bpf_misc.h`, `bpf_arena_spin_lock.h`, `ENABLE_ATOMICS_TESTS`, and address-space cast support.

## Integration Points
Integrates arena memory, atomic/spinlock support, and TC program execution for concurrency-oriented selftests.

## Risks
Unsupported atomic/address-space features set skip states. Incorrect lock handling could deadlock or leave counter mismatches. `-EOPNOTSUPP` is used as a feature signal.

## Test/Build Signals
Success is verifier acceptance, `test_skip` indicating supported execution where expected, zero return from `prog()`, and `counter` reaching the userspace-configured limit under concurrent runs.
