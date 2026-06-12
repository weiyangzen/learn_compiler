# Research: sources/llvm-project/libc/test/src/__support/CMakeLists.txt

## Purpose
Registers tests for libc internal support components and dispatches to support subdirectories.

## Important APIs/data structures
Uses `add_custom_target(libc-support-tests)`, many `add_libc_test` calls, conditional GPU/full-build guards, and subdirectories for CPP, File, RPC, OSUtil, FPUtil, fixed_point, HashTable, time, threads, wchar, and wctype.

## Control flow
Non-GPU tests cover allocation/block helpers first, full-build adds freelist heap when eligible, then common support tests and conversion/math support tests are registered before subdirectories are added.

## Dependencies
Depends on support targets such as block, freelist, high precision decimal, str-to-float/integer, integer literals, uint128, and many shared math support APIs.

## Integration points
Acts as the central build graph node for internal support library tests.

## Risks
The file has many long dependency lists; missing or stale entries can break isolated builds or hide support regressions under target guards.

## Test/build signals
Configured `libc-support-tests` target and successful registration of guarded tests/subdirectories are the key build signals.
