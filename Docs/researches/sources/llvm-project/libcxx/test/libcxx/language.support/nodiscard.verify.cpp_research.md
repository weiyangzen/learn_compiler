# Research: sources/llvm-project/libcxx/test/libcxx/language.support/nodiscard.verify.cpp

## Purpose

This file is a negative compile verification test covering `[[nodiscard]]` diagnostics for the `language.support` libc++ surface. It is intentionally scoped to the local libc++ test behavior encoded in this source and its immediate test harness usage.

## Important APIs/Data Structures

Included interfaces are `compare`, `coroutine`, `exception`, `initializer_list`, `new`, `typeinfo`, `typeindex`, `test_macros.h`. Local functions include `test`. Local helper types include `EmptyPromise`. Important macros/features referenced include `TEST_STD_VER`, `TEST_HAS_NO_RTTI`, `_LIBCPP_HAS_ALIGNED_ALLOCATION`. The file uses clang verify comments as the diagnostic-checking API.

## Control Flow

The `test` function intentionally discards each listed return value. The compile is expected to succeed only when the compiler also emits the annotated nodiscard warnings.

## Dependencies

The file depends on direct includes `compare`, `coroutine`, `exception`, `initializer_list`, `new`, `typeinfo`, `typeindex`, `test_macros.h`; standard libc++ test macros and feature gates.

## Integration Points

As a negative compile verification test, this source integrates with the libc++ lit suite under `language.support`. It protects the implementation-facing contract for this library area rather than serving as a public header itself.

## Risks

Key risks are diagnostic spelling and instantiation depth are compiler-sensitive.

## Test/Build Signals

Build/test signals are 49 expected warnings. `ADDITIONAL_COMPILE_FLAGS`: -Wno-deprecated; -D_LIBCPP_ENABLE_CXX17_REMOVED_UNEXPECTED_FUNCTIONS; -D_LIBCPP_ENABLE_CXX20_REMOVED_UNCAUGHT_EXCEPTION A passing signal is the lit result matching these local assertions, diagnostics, and feature restrictions.
