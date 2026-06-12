# Research: sources/llvm-project/lldb/unittests/Protocol/CMakeLists.txt

## Purpose
This CMake file defines the LLDB protocol unit test target for MCP protocol data and server behavior.

## Important APIs/Data Structures
It calls `add_lldb_unittest(ProtocolTests ...)` with `ProtocolMCPTest.cpp` and `ProtocolMCPServerTest.cpp`. Link libraries are `lldbHost`, `lldbProtocolMCP`, `lldbUtility`, and `LLVMTestingSupport`.

## Control Flow
CMake creates a single test executable containing the MCP serialization and server tests and links it against the protocol and host transport dependencies required by those tests.

## Dependencies
The target depends on the MCP protocol library, LLDB host support, utility code, and LLVM testing support.

## Integration Points
This file integrates MCP protocol tests into LLDB's unittest build and ensures the transport/server tests have the correct product libraries.

## Risks
The target is small but sensitive to whether MCP protocol code is built and exported through `lldbProtocolMCP`. Missing host transport symbols would surface as link errors.

## Test/Build Signals
Successful build signals that MCP protocol test sources compile and link; passing `ProtocolTests` validates serialization and server dispatch behavior.
