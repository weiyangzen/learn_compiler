# Research: sources/llvm-project/lldb/tools/lldb-mcp/CMakeLists.txt

## Purpose
This CMake file builds the `lldb-mcp` executable, a bridge between stdio and an LLDB MCP server.

## Important APIs/Data Structures
It defines `lldb-mcp` from `lldb-mcp.cpp`, links LLVM Support, and links LLDB Host, Initialization, Protocol, and Utility libraries.

## Control Flow
CMake creates the executable target and attaches LLDB/LLVM dependencies required for process launching, socket I/O, protocol metadata, and initialization.

## Dependencies
Dependencies include `lldbHost`, `lldbInitialization`, `lldbProtocol`, `lldbUtility`, and LLVM Support.

## Integration Points
The executable starts or connects to an MCP server exposed by the LLDB driver and forwards stdin/stdout traffic to it.

## Risks
The target relies on protocol and host support libraries; missing platform socket/process support can break runtime behavior even when it links.

## Test/Build Signals
Signals are successful `lldb-mcp` build and an end-to-end run that starts or finds an LLDB MCP server and forwards JSON protocol traffic.
