# Research: sources/llvm-project/libc/src/__support/libc_assert.h

## Purpose
Defines libc's internal `LIBC_ASSERT` macro, selecting either public C `assert` or a libc-internal failure path depending on build configuration.

## Important APIs/Data Structures
- `LIBC_ASSERT(COND)` is the public macro consumed by internal support code.
- `report_assertion_failure` exists in the internal branch as a helper-style reporting function.

## Control Flow
- When `LIBC_COPT_USE_C_ASSERT` is defined or `LIBC_FULL_BUILD` is absent, the macro delegates to `<assert.h>` unless already defined.
- Full libc builds write file/line/function details to stderr and exit with `0xFF` on failure.
- `NDEBUG` compiles assertions to a no-op in the internal branch.

## Dependencies
- The lightweight branch depends only on `<assert.h>`.
- The internal branch depends on OSUtil exit/io, `integer_to_string.h`, attributes/config, macro stringification, and optimization macros.

## Integration Points
- Used throughout libc support code for invariant checks without relying on abort implementation availability.
- Avoids `abort` and `__builtin_trap` in the internal path to reduce dependency and debugging ambiguity.

## Risks
- The internal failure path exits rather than aborting, which may surprise tests expecting signal semantics.
- Including `integer_to_string.h` creates a dependency chain that lower-level headers sometimes avoid explicitly.

## Test/Build Signals
- Build tests should cover public-assert, full-build debug, full-build `NDEBUG`, and pre-defined `LIBC_ASSERT` configurations.
- Runtime assertion tests should verify stderr content and exit code when feasible.
