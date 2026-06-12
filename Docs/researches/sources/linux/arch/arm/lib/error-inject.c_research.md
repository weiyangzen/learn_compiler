# Research: sources/linux/arch/arm/lib/error-inject.c

## Purpose
- Provides a tiny architecture helper for function-error-injection sites by rewriting the saved PC to return immediately to the caller.

## Important APIs/Data Structures
- Key C entry points include override_function_with_return.

## Control Flow
- Control flow is file-local and centers on the exported helper functions declared above.

## Dependencies
- Direct dependencies include linux/error-injection.h, linux/kprobes.h.

## Integration Points
- Used by the generic error-injection framework and guarded from probing by `NOKPROBE_SYMBOL`.

## Risks
- The main risk is architecture-specific behavior that is only exercised on the matching ARM core or board family.

## Test/Build Signals
- Primary signals are successful compilation of this object and any exported symbols, initcalls, or descriptor registrations it contributes.
