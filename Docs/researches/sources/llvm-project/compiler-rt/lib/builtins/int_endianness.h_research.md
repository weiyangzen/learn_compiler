# Research: sources/llvm-project/compiler-rt/lib/builtins/int_endianness.h

## Purpose
Internal endianness detection header for compiler-rt builtins that need stable access to high/low words inside integer and floating representations.

## Important APIs/Data Structures
Defines `_YUGA_LITTLE_ENDIAN` or `_YUGA_BIG_ENDIAN` based on compiler/target macros. It includes fallback logic for common platform endian definitions.

## Control Flow
The header uses preprocessor feature checks only. It selects exactly one endian mode or emits a compile-time error when no supported mode can be inferred.

## Dependencies
Depends on compiler predefined macros and occasionally platform endian headers through included standard/system configuration paths.

## Integration Points
Consumed by `int_types.h`, which uses the selected endian macro to lay out unions for 64- and 128-bit word access and floating representations.

## Risks
Incorrect detection corrupts union high/low word interpretation throughout integer and soft-float builtins. Bi-endian targets and unusual SDKs are the main risk.

## Test/Build Signals
Build signal is clean preprocessing on every supported target. Tests should include compile-only checks for little- and big-endian configurations and runtime word-order validation where possible.
