# Research: sources/linux/arch/s390/lib/spinlock.c

## Purpose
This file implements the out-of-line s390 spinlock and rwlock waiting logic, including a queued lock path for dedicated CPUs and a classic spinning path with virtualization-aware yielding.

## Important APIs/Data Structures
Global tuning state is `spin_retry`, configurable by boot parameter and sysctl. `struct spin_wait` models per-CPU queue nodes. Main entry points are `arch_spin_lock_setup()`, `arch_spin_lock_wait()`, `arch_spin_trylock_retry()`, `arch_read_lock_wait()`, `arch_write_lock_wait()`, and `arch_spin_relax()`. Internal helpers implement queued locking (`arch_spin_lock_queued()`), classic locking (`arch_spin_lock_classic()`), and low-level compare-exchange/load variants with optional NIAI facility hints.

## Control Flow
At init time the file sets a default retry count and registers a sysctl. For lock acquisition, `arch_spin_lock_wait()` selects the queued or classic algorithm based on whether the CPU is dedicated. The queued path chains per-CPU nodes, allows limited lock stealing, and yields to a preempted lock owner or queue head under virtualization. RW lock wait paths use a spinlock-based wait queue around shared counters.

## Dependencies
It depends on Linux spinlock/rwlock definitions, per-CPU lowcore state, s390 alternative instruction patching, machine/LPAR detection, and virtualization-aware `arch_vcpu_is_preempted()` and `smp_yield_cpu()` helpers.

## Integration Points
These are architecture hooks used by generic locking primitives on s390. The code also exposes a runtime knob via `/proc/sys/kernel/spin_retry` and a boot-time `spin_retry=` parameter.

## Risks
Locking code is concurrency-critical. Risks include queue corruption, starvation caused by lock stealing policy, or poor behavior under virtualization if owner-yield heuristics are wrong. The dedicated-vs-shared CPU split also means bugs may reproduce only on certain deployment models.

## Test/Build Signals
Build coverage is always-on for s390. Runtime confidence comes from general kernel locking correctness and performance under SMP/virtualized workloads; there is no file-local selftest in this work item.
