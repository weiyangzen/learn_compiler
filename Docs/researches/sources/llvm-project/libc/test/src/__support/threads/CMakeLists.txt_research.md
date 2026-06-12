# Research: sources/llvm-project/libc/test/src/__support/threads/CMakeLists.txt

## Purpose
Defines the top-level support-thread test target and conditionally registers thread support tests by platform and target availability.

## Important APIs/Data Structures
Uses CMake helpers `add_custom_target`, `add_libc_test`, `if(TARGET ...)`, and `add_subdirectory`. The suite name is `libc-support-threads-tests`.

## Control Flow
Creates the suite target, adds `futex_utils_test` only when the OS-specific futex target exists, and descends into `${LIBC_TARGET_OS}` when a matching subdirectory is present.

## Dependencies
The futex test depends on `libc.src.__support.threads.futex_utils`. Platform subdirectories add their own dependencies.

## Integration Points
This is the dispatch point connecting common thread support tests to Linux or Darwin-specific test definitions.

## Risks
The conditional target name includes `${LIBC_TARGET_OS}` but the dependency listed is the generic futex target, so target naming mismatches can skip coverage. Missing OS subdirectories silently omit platform tests.

## Test/Build Signals
CMake configuration should produce `libc-support-threads-tests` and include futex/platform tests only when their implementation targets exist.
