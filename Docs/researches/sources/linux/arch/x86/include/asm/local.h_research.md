# Research: sources/linux/arch/x86/include/asm/local.h

## Purpose
Implements x86 `local_t`, the lightweight local-counter primitive used for per-CPU style counters where fully locked atomic instructions are unnecessary or undesirable.

## Important APIs/Data Structures
- `local_t`, `LOCAL_INIT()`, `local_read()`, and `local_set()` define the basic type and value accessors.
- Arithmetic helpers include `local_inc()`, `local_dec()`, `local_add()`, `local_sub()`, the various `*_and_test()` helpers, and `local_add_return()` / `local_sub_return()`.
- Exchange and conditional helpers are provided by `local_cmpxchg()`, `local_try_cmpxchg()`, `local_xchg()`, and `local_add_unless()`.

## Control Flow
- Simple increment/decrement/add/subtract operations emit raw x86 instructions without a `LOCK` prefix.
- Conditional operations use `GEN_*_RMWcc()` helpers or local cmpxchg loops to compute condition flags or retry until the update sticks.
- The comments explicitly note that on x86-64 these are preferable to global atomics on SMP because they avoid `LOCK`.

## Dependencies
- Uses `atomic_long_t` as storage, plus x86 assembly helper macros from `asm/asm.h`.
- Includes per-CPU and generic atomic headers to align with the kernel's counter infrastructure.

## Integration Points
- Used by x86 code paths that want fast local counters without paying the global cacheline ownership costs of locked atomics.
- The `__local_*` aliases let common code map to the same implementation.

## Risks
- `local_t` is not a substitute for a globally synchronized atomic counter; using it for cross-CPU coordination would be incorrect.
- Because these are raw machine instructions, memory-ordering assumptions must come from the surrounding code, not from the primitive itself.

## Test/Build Signals
- Build and behavior differ subtly between 32-bit and 64-bit kernels because the optimization rationale is stronger on x86-64.
- Validation tends to come from architecture atomic tests and from callers that rely on per-CPU or scheduler-local counter semantics.
