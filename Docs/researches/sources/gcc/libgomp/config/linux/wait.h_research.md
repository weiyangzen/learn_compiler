# Research: sources/gcc/libgomp/config/linux/wait.h

## Purpose
Centralizes Linux wait/spin helpers shared by futex-based synchronization primitives.

## Important APIs/Data Structures
- Defines futex op constants `FUTEX_WAIT`, `FUTEX_WAKE`, and `FUTEX_PRIVATE_FLAG`.
- Declares `gomp_futex_wait` and `gomp_futex_wake`.
- Inline helpers `do_spin` and `do_wait`.

## Control Flow
- `do_spin` chooses between normal and throttled spin counts based on `gomp_managed_threads` versus `gomp_available_cpus`.
- It repeatedly loads the watched value and invokes `cpu_relax`; any observed change exits early.
- `do_wait` spins first and only then falls back to `futex_wait`.

## Dependencies
- Includes `libgomp.h`, `<errno.h>`, and an architecture-selected `<futex.h>`.
- Relies on global tuning variables `gomp_spin_count_var` and `gomp_throttled_spin_count_var`.

## Integration Points
- Included by Linux mutex, semaphore, and ptrlock implementations in this subset.
- Abstracts target-specific syscall details behind a common spin-then-sleep policy.

## Risks
- Performance tuning hinges on the spin-count heuristics.
- The header assumes each target-supplied `<futex.h>` provides `futex_wait`, `futex_wake`, and `cpu_relax`.

## Test/Build Signals
- Build signal is successful resolution of the target-specific futex header.
- Runtime signal is acceptable contention performance without missed wakeups.
