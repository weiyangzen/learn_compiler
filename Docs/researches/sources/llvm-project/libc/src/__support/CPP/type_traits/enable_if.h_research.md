# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/enable_if.h

## Purpose
Provides SFINAE enablement by boolean condition.

## Important APIs/Data Structures
`enable_if<B, T>` and `enable_if_t<B, T>`.

## Control Flow
Only the `true` specialization exposes `type`; false substitution fails.

## Dependencies
Depends on `type_identity`.

## Integration Points
Used by constrained overloads across CPP support.

## Risks
Errors can become hard failures if used outside substitution contexts.

## Test/Build Signals
Compile tests for enabled and disabled overloads.
