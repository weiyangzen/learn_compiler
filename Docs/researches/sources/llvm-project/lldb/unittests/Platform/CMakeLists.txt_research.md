# Research: sources/llvm-project/lldb/unittests/Platform/CMakeLists.txt

## Purpose
This CMake file defines the main LLDB platform unit-test target and includes Android and GDB-server platform test subdirectories.

## Important APIs and Data Structures
It uses `add_lldb_unittest(LLDBPlatformTests ...)` for shared platform tests and `add_subdirectory(Android)` plus `add_subdirectory(gdb-server)`. The test target lists `TestUtils.cpp`, Darwin/macOS tests, siginfo tests, and generic platform tests.

## Control Flow
CMake creates `LLDBPlatformTests`, links LLVM support and platform plugin libraries, then descends into Android and GDB-server subdirectories for specialized targets.

## Dependencies
The target links FreeBSD, Linux, MacOSX, and NetBSD platform plugins, `lldbUtilityHelpers`, and `LLVMTestingSupport`.

## Integration Points
This file is the build entry point for platform-unit coverage in this subset. It composes cross-platform and OS-specific platform plugin tests.

## Risks
The test target links several platform plugins at once, so global plugin registration ordering and teardown assumptions can affect tests.

## Test/Build Signals
Successful configuration and build create `LLDBPlatformTests` plus the nested Android and platform-gdb-server test targets.
