# Research: sources/llvm-project/lldb/source/Protocol/MCP/CMakeLists.txt

## Purpose
This file builds the MCP protocol support library for LLDB. It groups JSON-RPC protocol serialization, server handling, tool definitions, transport, and MCP-specific errors.

## Important APIs and Data Structures
The target is `lldbProtocolMCP`, created with `add_lldb_library(... NO_PLUGIN_DEPENDENCIES ...)`. Sources are `MCPError.cpp`, `Protocol.cpp`, `Server.cpp`, `Tool.cpp`, and `Transport.cpp`.

## Control Flow
CMake creates a non-plugin library target and links required LLVM and LLDB libraries. Runtime control flow is implemented in the listed sources.

## Dependencies
The target links LLVM `Support` plus LLDB `lldbHost` and `lldbUtility`. These provide JSON/error helpers, host paths/file system access, main-loop and transport utilities.

## Integration Points
This library is included by `source/Protocol/CMakeLists.txt` and is intended for consumers that need MCP server/protocol support without plugin dependencies.

## Risks
The `NO_PLUGIN_DEPENDENCIES` choice means this library must avoid accidental dependencies on plugin targets. Adding server functionality that touches debugger subsystems may require careful linkage review.

## Test/Build Signals
Build signals include successful compilation of all MCP sources and absence of plugin dependency cycles. Functional tests should cover JSON round trips, server initialization, tools/list, tools/call, resources/list, resources/read, and transport logging.
