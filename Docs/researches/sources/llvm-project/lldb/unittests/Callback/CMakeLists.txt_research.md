# Research: sources/llvm-project/lldb/unittests/Callback/CMakeLists.txt

## Purpose
Defines callback-related LLDB unit tests.

## Important APIs/data structures
Uses `add_lldb_unittest(LLDBCallbackTests ...)` with `TestBreakpointSetCallback.cpp`, LLVM `Support`, and LLDB/plugin/test helper libraries including `lldbBreakpoint`, `lldbCore`, `LLVMTestingSupport`, `lldbUtilityHelpers`, and `lldbPluginPlatformMacOSX`.

## Control flow
CMake registers one test executable and supplies the libraries required to create a debugger, platform, target, and breakpoint callback.

## Dependencies
Depends on the top-level unit-test helper and macOS platform plugin availability.

## Integration points
Integrated by the top-level unittests CMake file through `add_subdirectory(Callback)`.

## Risks
The test target is tied to MacOSX platform plugin linkage even though it uses a remote macOS platform abstraction. Missing plugin symbols would break linking.

## Test/build signals
Build signal is successful `LLDBCallbackTests` creation and link; runtime signal is the callback gtest passing.
