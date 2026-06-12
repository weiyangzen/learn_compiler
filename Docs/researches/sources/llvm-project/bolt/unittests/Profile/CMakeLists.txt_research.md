# Research: sources/llvm-project/bolt/unittests/Profile/CMakeLists.txt

## Purpose
This CMake file builds BOLT profile unit tests.

## Important APIs/data structures
It sets link components to `DebugInfoDWARF`, `Object`, and `${LLVM_TARGETS_TO_BUILD}`, declares `ProfileTests` from `DataAggregator.cpp` and `PerfSpeEvents.cpp`, links `LLVMBOLTCore`, `LLVMBOLTProfile`, and `LLVMTargetParser`, and defines target availability macros.

## Control flow
CMake declares the test binary, links libraries, then loops over `BOLT_TARGETS_TO_BUILD` to define macros such as `AARCH64_AVAILABLE`.

## Dependencies
It depends on LLVM target builds, BOLT profile/core libraries, and the parent unittest helper.

## Integration points
The target packages parser and perf-event unit tests for BOLT profiling.

## Risks
Using `${LLVM_TARGETS_TO_BUILD}` in link components while macros come from `BOLT_TARGETS_TO_BUILD` requires consistent configuration.

## Test/build signals
Successful build produces `ProfileTests` with architecture-gated profile tests enabled.
