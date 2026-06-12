# Research: sources/llvm-project/libc/test/src/__support/time/darwin/CMakeLists.txt

## Purpose
Registers the Darwin `clock_gettime` support test under the common time support suite.

## Important APIs/Data Structures
Uses `add_libc_test` to define target `clock_gettime` with source `clock_gettime.cpp`.

## Control Flow
When the Darwin time subdirectory is included, this file adds one test binary to `libc-support-time-tests`.

## Dependencies
Depends on libc `cpp::expected` support and Darwin `clock_gettime` support.

## Integration Points
Connects Darwin internal time support to the platform-selected test suite.

## Risks
The target name mirrors the function name, so downstream scripts should distinguish the test target from the implementation target.

## Test/Build Signals
Configuration signal is a `clock_gettime` test target with the expected support dependencies.
