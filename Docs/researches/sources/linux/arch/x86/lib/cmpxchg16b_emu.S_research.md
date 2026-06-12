# Research: sources/linux/arch/x86/lib/cmpxchg16b_emu.S

## Purpose
Emulates per-CPU `cmpxchg16b` on x86-64 for environments that need a non-lock-prefixed compare-exchange against percpu memory.

## Important APIs/Data Structures
- Defines `this_cpu_cmpxchg16b_emu`.
- Operates on a 16-byte percpu location at `%rsi`, with old value in `%rax:%rdx` and new value in `%rbx:%rcx`.

## Control Flow
- Saves flags, disables interrupts, compares the two 64-bit halves in percpu memory, and either stores the new value and sets ZF or reloads the observed old value and clears ZF.
- Restores flags and returns with the conventional compare-exchange register results.

## Dependencies
- Includes linkage support plus `asm/percpu.h` and `asm/processor-flags.h`.
- Depends on percpu address-space annotations and x86 flag conventions.

## Integration Points
- Used as an architecture fallback/helper where native `cmpxchg16b` semantics on percpu storage are unavailable or unsuitable.
- Complements `cmpxchg8b_emu.S` for the 32-bit case.

## Risks
- Explicitly not LOCK-prefixed and not NMI-safe, so it is only correct in narrow contexts.
- Interrupt disabling protects against ordinary concurrency on one CPU, not against all asynchronous observers.

## Test/Build Signals
- Built into 64-bit x86 library selection.
- Validation is largely architectural: calling convention, ZF behavior, and percpu access correctness must match callers’ expectations.
