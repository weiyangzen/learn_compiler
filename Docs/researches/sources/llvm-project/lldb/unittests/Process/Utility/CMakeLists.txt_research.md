# Research: sources/llvm-project/lldb/unittests/Process/Utility/CMakeLists.txt

## Purpose
This CMake file defines the process utility unit-test target for LLDB.

## Important APIs and Data Structures
It conditionally adds `RegisterContextFreeBSDTest.cpp` when `CMAKE_SYSTEM_NAME` is FreeBSD and NetBSD register-context tests when on NetBSD. It always defines `ProcessUtilityTests` with core memory range, Linux proc maps, AArch64 MTE, and generic register-context tests.

## Control Flow
CMake builds a source list based on host system, creates the unit-test executable, links LLVM support, and links `lldbPluginProcessUtility`.

## Dependencies
The target depends on the process utility plugin and LLVM support. Conditional tests additionally depend on host OS register headers.

## Integration Points
This file integrates low-level process utility tests covering register descriptions, memory maps, memory tagging, and core-file memory range merging.

## Risks
Host-conditional source inclusion means FreeBSD/NetBSD register-layout coverage is absent on most hosts. Utility plugin API changes can affect many tests at once.

## Test/Build Signals
Successful build creates `ProcessUtilityTests`; passing tests signal stable behavior in the process utility support layer.
