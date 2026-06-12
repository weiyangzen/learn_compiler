# Research: sources/llvm-project/compiler-rt/lib/tysan/tysan_flags.inc

## Purpose
This include file declares TypeSanitizer-specific runtime flags through the `TYSAN_FLAG` macro.

## Important APIs/data structures
It defines `print_stacktrace` and `halt_on_error`, with defaults `false`. The file requires callers to define `TYSAN_FLAG` before inclusion.

## Control flow
`tysan.h` includes this file to declare fields in `Flags`; `tysan.cpp` includes it to set defaults and register flags with the sanitizer flag parser.

## Dependencies
It depends on macro inclusion by `tysan.h` and `tysan.cpp`; it has no standalone definitions.

## Integration points
The flags are parsed from `TYSAN_OPTIONS` and influence diagnostic stack printing and termination after the first error.

## Risks
Because this is macro-generated, adding a flag requires all inclusion contexts to handle its type and default. Incorrect defaults change runtime behavior globally.

## Test/build signals
Compilation catches missing `TYSAN_FLAG`. TySan runtime tests with `TYSAN_OPTIONS` can validate flag parsing and behavior.
