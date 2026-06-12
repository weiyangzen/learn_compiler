# Research: sources/llvm-project/lldb/tools/lldb-fuzzer/CMakeLists.txt

## Purpose
Provides the umbrella CMake entry for LLDB fuzzers.

## Important APIs/Data Structures
It contains only `add_subdirectory` calls for command interpreter, DWARF expression, expression, target, and shared utils fuzzing directories.

## Control Flow
When fuzzers are enabled in a build, CMake descends into each listed subdirectory and lets each harness decide whether to create targets based on toolchain support and feature flags.

## Dependencies
Depends on the subdirectory CMake files in this group and LLDB/LLVM's fuzzer CMake infrastructure.

## Integration Points
Integrates all LLDB fuzzer targets into a common tools subtree without defining behavior itself.

## Risks
Adding a new fuzzer requires updating this file; removing/renaming subdirectories breaks configuration. The file has no feature gates, so unsupported configurations must be handled in children.

## Test/Build Signals
Build signal is CMake configure reaching all fuzzer subdirectories. Individual target availability is signaled by the child `add_llvm_fuzzer` checks.
