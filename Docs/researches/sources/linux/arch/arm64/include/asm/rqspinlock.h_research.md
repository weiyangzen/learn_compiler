# Research: sources/linux/arch/arm64/include/asm/rqspinlock.h

## Purpose
This header overrides the generic queued-spinlock conditional-wait helper for arm64 so rqspinlock time-based waiting does not deadlock on platforms without event-stream wakeups.

## Important APIs/data structures
Key exports are `smp_cond_time_check_count`, the fallback helper `__smp_cond_load_relaxed_spinwait()`, the WFE-oriented helper `__smp_cond_load_acquire_timewait()`, the public `smp_cond_load_acquire_timewait()` macro, and `res_smp_cond_load_acquire(v, c)`. The rest of rqspinlock support comes from `asm-generic/rqspinlock.h`.

## Control flow
The public helper selects between two waiting strategies. If `arch_timer_evtstrm_available()` reports event-stream support, the code uses the acquire-load plus `__cmpwait_relaxed()` path and checks the timeout after each wait. Otherwise it falls back to a polling loop that periodically calls `cpu_relax()` and only checks time every `smp_cond_time_check_count` iterations to amortize cost. In the non-WFE path, it finishes with `smp_acquire__after_ctrl_dep()` to recover acquire semantics.

## Dependencies
It depends on `asm/barrier.h` and on generic rqspinlock definitions. It also assumes timer/event-stream capability helpers are available through surrounding arm64 low-level headers.

## Integration points
The rqspinlock implementation in generic code uses `res_smp_cond_load_acquire()`. This arm64 override is specifically motivated by the architecture’s WFE/cmpwait behavior and scheduler lock wait loops.

## Risks
This is a concurrency-sensitive file. The comments explain that the generic WFE-based scheme can stall forever if no store targets the watched byte and event streams are absent. Any regression in the selection logic or memory-ordering compensation would produce hangs or subtle lock ordering bugs under contention.

## Test/build signals
Validation requires lock-contention runtime testing on systems with and without event-stream support. There are no built-in asserts, so the primary signal is absence of scheduler lockups and correct timeout-sensitive behavior.
