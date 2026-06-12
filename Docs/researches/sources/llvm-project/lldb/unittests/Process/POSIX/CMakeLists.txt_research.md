# Research: sources/llvm-project/lldb/unittests/Process/POSIX/CMakeLists.txt

## Purpose
This CMake file defines the POSIX process unit-test target.

## Important APIs and Data Structures
It uses `add_lldb_unittest(ProcessPOSIXTests NativeProcessELFTest.cpp)` and links `lldbHost` plus `lldbPluginProcessPOSIX`.

## Control Flow
CMake creates `ProcessPOSIXTests` from `NativeProcessELFTest.cpp` and attaches the host and POSIX process plugin libraries.

## Dependencies
The target depends on LLDB host support and the POSIX native process plugin.

## Integration Points
It integrates ELF auxiliary-vector and dynamic-loader image-info tests into the LLDB process test suite.

## Risks
The target is narrow; changes in native process test-support utilities or POSIX plugin APIs can break the single test source.

## Test/Build Signals
Successful build produces `ProcessPOSIXTests`. Passing indicates native POSIX ELF helper behavior remains compatible with the test cases.
