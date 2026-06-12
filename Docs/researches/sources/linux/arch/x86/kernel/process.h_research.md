# Research: sources/linux/arch/x86/kernel/process.h

## Purpose
This header provides the tiny shared inline wrapper that decides whether a context switch needs the expensive x86 “extra” work beyond the raw register/TLS swap.

## Important APIs/Data Structures
It declares `__switch_to_xtra()` and defines `switch_to_extra(struct task_struct *prev, struct task_struct *next)`.

## Control Flow
`switch_to_extra()` reads the outgoing and incoming thread flags, optionally masks out `_TIF_SPEC_IB` when conditional STIBP is disabled, and invokes `__switch_to_xtra()` only if either task has bits in the context-switch work masks.

## Dependencies
It depends on thread-flag definitions, `read_task_thread_flags()`, `switch_to_cond_stibp`, and the speculation-control header.

## Integration Points
Both `process_32.c` and `process_64.c` call this helper inside `__switch_to()` after they have handled the architecture-specific register/TLS pieces. It is the gate that keeps the hot path cheap when no extra work is pending.

## Risks
Because this is an optimization boundary, mistakes change behavior rather than just performance. If the mask logic misses a relevant TIF bit, hardware state updates in `__switch_to_xtra()` will be skipped.

## Test/Build Signals
There is no standalone test, but all context-switch-sensitive features such as I/O bitmaps, block-step, TSC disable, CPUID faulting, and speculation mitigations depend on this inline dispatch remaining correct.
