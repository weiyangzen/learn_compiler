# Research: sources/llvm-project/lldb/unittests/tools/lldb-server/tests/CMakeLists.txt

## Purpose
Defines the LLDBServerTests gtest target and links it with server/client parsing support.

## Important APIs/Data Structures
add_lldb_unittest, LINK_COMPONENTS, LINK_LIBS, add_dependencies, ALL_LLDB_TEST_EXECUTABLES.

## Control Flow
Registers LLGSTest.cpp, MessageObjects.cpp, TestBase.cpp, and TestClient.cpp as LLDBServerTests, links LLDB host/core/interpreter/target/platform/gdb-remote libraries plus LLVMTestingSupport, and adds dependencies on lldb-server and helper executables.

## Dependencies
Depends on lldb-server target, helper executable list, LLDB libraries, and LLVM Support.

## Integration Points
Connects the remote server protocol tests into the LLDB unittest build with the required inferior executable dependencies.

## Risks
Unconditional dependency on lldb-server appears even when compile-time macros may select debugserver, so build configuration must provide that target.

## Test/Build Signals
Build/link of LLDBServerTests and dependency ordering are the primary build signals; runtime comes from LLGSTest.
