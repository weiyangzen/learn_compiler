# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_stoptheworld_testlib.cpp

## Purpose
This auxiliary source builds a shared library used to exercise stop-the-world behavior from code outside the main test binary.

## Important APIs/Data Structures
It defines a `Callback` receiving `SuspendedThreadsList`, a `SuspenderThread` pthread entry, and uses dynamic-loading related headers on supported platforms.

## Control Flow
The helper starts a suspender thread that calls `StopTheWorld` with a local callback. The callback inspects suspended-thread information and returns control to the test harness/library user.

## Dependencies
The file is platform-gated by sanitizer platform macros and uses pthreads, unistd, dlfcn, stdio/stddef, and `sanitizer_stoptheworld.h`.

## Integration Points
It supports the stop-the-world test suite by verifying behavior through a separately loaded object, closer to sanitizer deployment inside shared runtimes.

## Risks
Shared-library loading and thread suspension interactions are platform-sensitive. The helper must avoid doing complex work in the callback that would invalidate stop-the-world assumptions.

## Test/Build Signals
Successful compilation/linkage and use by stop-the-world tests indicates the helper library can invoke sanitizer suspension APIs from a DSO context.
