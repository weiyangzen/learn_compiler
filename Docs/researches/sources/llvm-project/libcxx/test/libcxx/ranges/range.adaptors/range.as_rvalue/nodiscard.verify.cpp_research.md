# Research: sources/llvm-project/libcxx/test/libcxx/ranges/range.adaptors/range.as_rvalue/nodiscard.verify.cpp

## Purpose

This file is a negative compile verification test covering `[[nodiscard]]` diagnostics for the `range.as_rvalue` libc++ surface. It is intentionally scoped to the local libc++ test behavior encoded in this source and its immediate test harness usage.

## Important APIs/Data Structures

Included interfaces are `ranges`, `utility`, `test_range.h`. Local functions include `test`. Local helper types include `NonSimpleView`. The test directly exercises `std::ranges` customization points or view adaptor members. The file uses clang verify comments as the diagnostic-checking API.

## Control Flow

The `test` function intentionally discards each listed return value. The compile is expected to succeed only when the compiler also emits the annotated nodiscard warnings.

## Dependencies

The file depends on direct includes `ranges`, `utility`, `test_range.h`; range test scaffolding.

## Integration Points

As a negative compile verification test, this source integrates with the libc++ lit suite under `ranges/range.adaptors/range.as_rvalue`. It protects the implementation-facing contract for this library area rather than serving as a public header itself.

## Risks

Key risks are diagnostic spelling and instantiation depth are compiler-sensitive.

## Test/Build Signals

Build/test signals are 1 static assertions; 10 expected warnings. `REQUIRES`: std-at-least-c++23 A passing signal is the lit result matching these local assertions, diagnostics, and feature restrictions.
