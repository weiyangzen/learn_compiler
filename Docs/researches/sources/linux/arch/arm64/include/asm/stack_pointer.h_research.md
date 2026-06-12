# Research: sources/linux/arch/arm64/include/asm/stack_pointer.h

## Purpose
This header provides a C-visible symbol for the current hardware stack pointer register on arm64.

## Important APIs/data structures
It exports `register unsigned long current_stack_pointer asm ("sp");`.

## Control flow
There is no control flow. The declaration simply binds a C lvalue to the architectural `sp` register.

## Dependencies
It depends on compiler support for explicit register variables.

## Integration points
`asm/thread_info.h`, `asm/stacktrace.h`, and other low-level code use `current_stack_pointer` to reason about current stack placement without an extra helper function.

## Risks
Register variable declarations are compiler-sensitive and unsuitable for casual use. Any change here affects low-level stack checks across the architecture.

## Test/build signals
Validation is indirect: successful compilation and correct stack-range checks at runtime. There are no self-checks.
