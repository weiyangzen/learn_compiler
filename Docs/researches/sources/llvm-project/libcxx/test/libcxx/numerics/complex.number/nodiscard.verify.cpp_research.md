# Research: sources/llvm-project/libcxx/test/libcxx/numerics/complex.number/nodiscard.verify.cpp

## Purpose

This file is a negative compile verification test covering `[[nodiscard]]` diagnostics for the `complex.number` libc++ surface. It is intentionally scoped to the local libc++ test behavior encoded in this source and its immediate test harness usage.

## Important APIs/Data Structures

Included interfaces are `complex`, `utility`, `test_macros.h`. Local functions include `test`. Important macros/features referenced include `TEST_STD_VER`. The file uses clang verify comments as the diagnostic-checking API.

## Control Flow

The `test` function intentionally discards each listed return value. The compile is expected to succeed only when the compiler also emits the annotated nodiscard warnings.

## Dependencies

The file depends on direct includes `complex`, `utility`, `test_macros.h`; standard libc++ test macros and feature gates.

## Integration Points

As a negative compile verification test, this source integrates with the libc++ lit suite under `numerics/complex.number`. It protects the implementation-facing contract for this library area rather than serving as a public header itself.

## Risks

Key risks are diagnostic spelling and instantiation depth are compiler-sensitive.

## Test/Build Signals

Build/test signals are 53 expected warnings. No special lit directives are declared in this file. A passing signal is the lit result matching these local assertions, diagnostics, and feature restrictions.
