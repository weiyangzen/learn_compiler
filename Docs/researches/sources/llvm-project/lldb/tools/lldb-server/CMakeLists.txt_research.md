# Research: sources/llvm-project/lldb/tools/lldb-server/CMakeLists.txt

## Purpose
This CMake file builds the multi-mode `lldb-server` executable and generated option parsers for gdbserver and platform subcommands.

## Important APIs/Data Structures
It TableGens `LLGSOptions.inc` and `PlatformOptions.inc`, computes platform-specific `LLDB_PLUGINS`, and calls `add_lldb_tool(lldb-server ...)` with gdbserver, platform, utility, and initializer sources.

## Control Flow
Configure-time TableGen targets are created first. Platform/process/object-file plugins are selected by host OS, then the executable links LLDB Host, Initialization, Version, instruction plugins, system libs, and generated option dependencies.

## Dependencies
Dependencies include LLVM Option/Support, LLDB Host/Initialization/Version, platform process plugins, object-file plugins, instruction emulation plugins, and system libraries.

## Integration Points
The executable dispatches to `gdbserver` and `platform` modes and is used for remote debugging and platform services.

## Risks
Plugin selection is platform-specific; missing native process or object-file plugins can produce a server that builds but cannot debug correctly. TableGen option dependencies must remain synchronized.

## Test/Build Signals
Signals are generated option includes, successful `lldb-server` build, and smoke tests for `lldb-server gdbserver --help`, `lldb-server platform --help`, and version mode.
