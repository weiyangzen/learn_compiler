# Research: sources/llvm-project/libcxx/test/support/assert_macros.h

## Purpose
Defines richer assertion and exception-checking macros for libc++ tests, intended to provide non-localized diagnostics and optional extra logging.

## Important APIs/Data Structures
Provides `test_eprintf`, overloaded `test_log`, `test_fail`, `test_require`, and macros `TEST_FAIL`, `TEST_REQUIRE`, `TEST_LIBCPP_REQUIRE`, `TEST_DOES_NOT_THROW`, `TEST_THROWS_TYPE`, and `TEST_VALIDATE_EXCEPTION`.

## Control Flow
Failure helpers log condition/file/line/message to `stderr` and abort. Exception macros wrap expressions in `try`/`catch` when exceptions are enabled, otherwise they degrade to no-op or direct expression evaluation as appropriate.

## Dependencies
Depends on `test_macros.h`, `<cstdio>`, and `<cstdlib>`.

## Integration Points
Used by newer libc++ tests needing better failure diagnostics than plain `assert`. `TEST_LIBCPP_REQUIRE` only checks in libc++ builds and compiles to nothing elsewhere.

## Risks
Macros abort immediately and are intended for tests only. The header notes these macros require C++20 or newer in practice, so older tests should not assume broad compatibility.

## Test/Build Signals
Header-only support. Dependent tests signal failures through process abort with diagnostic output.
