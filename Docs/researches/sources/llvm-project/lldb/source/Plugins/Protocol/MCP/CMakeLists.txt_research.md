# Research: sources/llvm-project/lldb/source/Plugins/Protocol/MCP/CMakeLists.txt

## Purpose
Defines the MCP protocol server plugin target.

## Important APIs and Data Structures
Uses `add_lldb_library(lldbPluginProtocolServerMCP PLUGIN ...)` with `ProtocolServerMCP.cpp`, `Resource.cpp`, and `Tool.cpp`. It links LLVM `Support` plus `lldbHost`, `lldbProtocolMCP`, and `lldbUtility`.

## Control Flow
CMake groups the MCP server, resource provider, and tools into one plugin library that can be registered by `ProtocolServerMCP`.

## Dependencies
Depends on LLDB host socket/main-loop support, protocol MCP core library, utility library, and LLVM support.

## Integration Points
Integrates MCP protocol server code into the LLDB plugin build system so `ProtocolServerMCP::Initialize` can register it.

## Risks
Link omissions will surface as missing socket, server, or utility symbols. Adding tools/resources without listing source files would leave runtime registration incomplete.

## Test/Build Signals
Build success of `lldbPluginProtocolServerMCP` and plugin discovery are the main signals. Tests should instantiate the plugin and verify server start/stop plus tool/resource availability.
