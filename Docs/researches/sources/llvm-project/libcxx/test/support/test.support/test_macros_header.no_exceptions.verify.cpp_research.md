# Research: sources/llvm-project/libcxx/test/support/test.support/test_macros_header.no_exceptions.verify.cpp

## Purpose
Verifies that `test_macros.h` defines `TEST_HAS_NO_EXCEPTIONS` when tests are built without exception support.

## Important APIs/Data Structures
The tested surface is the `TEST_HAS_NO_EXCEPTIONS` macro and the compiler diagnostic for disabled exception syntax.

## Control Flow
The preprocessor errors if the macro is missing. The function `f` intentionally uses `try`/`catch` with an `expected-error` annotation.

## Dependencies
Includes `test_macros.h`. Lit requires the `no-exceptions` feature.

## Integration Points
Supports all tests that branch on exception availability or use verify-mode diagnostics.

## Risks
The expected diagnostic text is compiler-sensitive. The test assumes the driver genuinely disables exceptions.

## Test/Build Signals
Verify-mode success confirms both macro definition and expected compiler rejection of exception syntax.
