# Research: sources/gcc/libgfortran/runtime/fpu.c

## Purpose
Connects compiler-selected floating-point exception policy to platform-specific FPU configuration.

## Important APIs/data structures
- `set_fpe(int exceptions)`: exported front-end entry point.
- Shared state: `options.fpe`.
- Platform hook: `set_fpu()` from `fpu-target.h`.

## Control flow
- `set_fpe` simply stores the exception mask in runtime-global `options.fpe` and immediately calls `set_fpu()` to apply it.

## Dependencies
- Includes `libgfortran.h` and the platform-specific `fpu-target.h`.
- Depends on the `options` global defined in runtime initialization code.

## Integration points
- Called from compiler-generated startup or option setup code.
- `main.c` also conditionally calls `set_fpu()` during constructor-based initialization if `options.fpe` is already nonzero.
- `stop.c` later queries exception flags for reporting, so this file is part of the same FPE feature chain.

## Risks
- The real semantics are deferred to `fpu-target.h`; portability issues live behind that include.
- Global mutable FPU state can affect all user computations, so misapplied exception masks are process-wide.

## Test/build signals
- Useful tests should verify that selected exception masks actually trap or flag as intended on supported targets.
- Build behavior is inherently target-sensitive because the implementation is split into included per-platform code.
- The minimal wrapper means failures often surface only in integration tests, not unit tests.
