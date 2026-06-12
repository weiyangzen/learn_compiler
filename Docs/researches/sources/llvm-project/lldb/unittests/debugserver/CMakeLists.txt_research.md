# Research: sources/llvm-project/lldb/unittests/debugserver/CMakeLists.txt

## Purpose
Defines debugserver unit test targets and their Darwin/embedded variants.

## Important APIs/Data Structures
add_lldb_unittest, target_include_directories, set_property COMPILE_DEFINITIONS, APPLE_EMBEDDED conditional, LINK_COMPONENTS, LINK_LIBS.

## Control Flow
The main debugserverTests target includes JSONTest.cpp, RNBSocketTest.cpp, and debugserver_LogCallback.cpp, links debugserver common and host libraries, and adds debugserver source include directories. On APPLE_EMBEDDED it adds compile definitions and a NonUI-linked target.

## Dependencies
Depends on LLDB CMake test infrastructure, lldbDebugserverCommon or lldbDebugserverCommon_NonUI, lldbHost, lldbHostHelpers, and LLVMTestingSupport.

## Integration Points
Connects debugserver communication and JSON tests into LLDB's unit-test build while accommodating embedded Apple variants.

## Risks
The header include paths reach into debugserver source directories, so source layout changes can break this target. Non-Apple builds still see tests because they use LLDB Host APIs, but debugserver implementation is Darwin-specific.

## Test/Build Signals
Build/link success of debugserverTests and optional debugserverNonUITests is the main signal before runtime gtests execute.
