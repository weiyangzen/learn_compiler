# Research: sources/llvm-project/libcxx/test/support/test.support/test_macros_header.no_rtti.verify.cpp

## Purpose
Verifies that `test_macros.h` defines `TEST_HAS_NO_RTTI` when RTTI is disabled.

## Important APIs/Data Structures
Tests the `TEST_HAS_NO_RTTI` macro with a polymorphic base `A`, derived `B`, and a `dynamic_cast`.

## Control Flow
The preprocessor errors if the macro is missing. Function `f` performs an intentionally invalid `dynamic_cast` under no-RTTI mode with an expected diagnostic.

## Dependencies
Includes `test_macros.h`. Lit requires `no-rtti`.

## Integration Points
Protects RTTI feature detection used across typeinfo, exception, and polymorphism tests.

## Risks
Expected diagnostic wording can vary by compiler. The test depends on actual `-fno-rtti` style configuration.

## Test/Build Signals
Verify-mode success confirms the macro and compiler diagnostic path for disabled RTTI.
