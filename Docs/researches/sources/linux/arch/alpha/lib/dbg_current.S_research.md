# Research: sources/linux/arch/alpha/lib/dbg_current.S

## Purpose
Provides a debugging `_mcount` variant that traps if the current task pointer implied by the stack is inconsistent.

## Important APIs/Data Structures
- Global function: `_mcount`.
- Uses `PAL_bugchk` via `call_pal`.

## Control Flow
`_mcount` computes the expected stack window around the current pointer, checks whether the current stack pointer lies within that range, and calls into PAL bugcheck if it does not. Otherwise it returns immediately.

## Dependencies
- `asm/pal.h` for `PAL_bugchk`.
- Profiling/debug builds that redirect `_mcount` to this implementation.

## Integration Points
- Replaces normal profiling hook behavior in a debug configuration to validate task/current assumptions.

## Risks
- Intended only for debug use; enabling it in the wrong context would turn instrumentation into fatal checks.
- Assumes the stack layout and `current` derivation method match the kernel configuration.

## Test/Build Signals
- Build should resolve `_mcount`.
- Runtime signal is immediate PAL bugcheck on stack/current inconsistencies during instrumented execution.
