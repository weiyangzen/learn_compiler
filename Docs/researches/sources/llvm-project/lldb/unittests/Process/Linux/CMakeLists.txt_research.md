# Research: sources/llvm-project/lldb/unittests/Process/Linux/CMakeLists.txt

## Purpose
This CMake file defines Linux-specific process unit tests.

## Important APIs and Data Structures
It uses `add_lldb_unittest(ProcessLinuxTests ...)` with `PerfTests.cpp` and `ProcfsTests.cpp`, and links `lldbPluginProcessLinux`.

## Control Flow
CMake creates the `ProcessLinuxTests` executable from the listed sources and links it against the Linux process plugin.

## Dependencies
The target depends on Linux process plugin code and, through the sources, Linux procfs/perf support and GoogleTest/GoogleMock.

## Integration Points
This file integrates Linux perf timestamp conversion and procfs parsing tests into the process test suite.

## Risks
The target is Linux-specific in practice and may include tests that skip or compile conditionally depending on host architecture and kernel features.

## Test/Build Signals
Successful build creates `ProcessLinuxTests`. Passing tests indicate procfs parsing and, on x86_64 with available data, perf TSC conversion behavior.
