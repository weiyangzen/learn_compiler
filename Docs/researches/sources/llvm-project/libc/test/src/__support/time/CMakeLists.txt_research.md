# Research: sources/llvm-project/libc/test/src/__support/time/CMakeLists.txt

## Purpose
Defines the common support-time test target and dispatches into an OS-specific time test directory when present.

## Important APIs/Data Structures
Uses `add_custom_target` and conditional `add_subdirectory(${LIBC_TARGET_OS})`.

## Control Flow
Creates `libc-support-time-tests`, then checks for a subdirectory matching the configured target OS and adds it.

## Dependencies
No direct test dependencies are declared in this file; platform subdirectories own their test dependencies.

## Integration Points
Provides the suite anchor for Darwin and Linux time support tests.

## Risks
If no OS directory exists for a target, the suite is created without tests, which can hide missing platform coverage.

## Test/Build Signals
CMake configuration should create the suite and include OS-specific tests only when the matching subdirectory exists.
