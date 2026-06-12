# Research: sources/llvm-project/lldb/tools/lldb-test/CMakeLists.txt

## Purpose
This CMake file builds the `lldb-test` utility used for LLDB internal testing.

## Important APIs/Data Structures
It retrieves `LLDB_ALL_PLUGINS`, defines `add_lldb_tool(lldb-test FormatUtil.cpp lldb-test.cpp SystemInitializerTest.cpp ...)`, links LLDB component libraries and plugins, and configures Python RPATH when needed.

## Control Flow
CMake creates the tool target, links core LLDB libraries and all registered plugins, applies Python runtime paths, and adds source/binary include directories.

## Dependencies
Dependencies include many LLDB libraries: Breakpoint, Core, DataFormatters, Expression, Host, Initialization, Interpreter, Symbol, Target, Utility, Version, and all plugins.

## Integration Points
`lldb-test` shares formatting utilities and a full test initializer to inspect or test LLDB internals.

## Risks
Linking all plugins makes the target broad and sensitive to plugin registration changes. Python RPATH configuration is necessary for builds with Python integration.

## Test/Build Signals
Signals are successful `lldb-test` build and execution of relevant LLDB test-suite commands that use it.
