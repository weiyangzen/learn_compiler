# Research: sources/llvm-project/compiler-rt/lib/orc/tests/tools/CMakeLists.txt

## Purpose

`tests/tools/CMakeLists.txt` registers the ORC runtime executor test tool with the helper macro defined by the parent test CMake file.

## Important APIs and Data Structures

The single build API call is `add_orc_tool(orc-rt-executor SOURCES orc-rt-executor.cpp)`.

## Control Flow

During CMake configuration, the parent `add_orc_tool` macro expands this declaration across supported architectures, links each generated executable with the ORC runtime test library, and adds it under the `OrcRTTools` target.

## Dependencies

The file depends on the parent scope defining `add_orc_tool`, `ORC_TEST_ARCH`, runtime libraries, compile flags, and link flags before this subdirectory is processed.

## Integration Points

It connects `orc-rt-executor.cpp` to the compiler-rt generated-test infrastructure so the placeholder executor binary can be built with the ORC runtime.

## Risks

This file has no local guards; if included without the parent definitions it would fail. Tool generation is Unix-gated by the parent macro, so unsupported platforms will not produce the tool.

## Test and Build Signals

Build signals are generated `orc-rt-executor-<arch>` tool targets under `OrcRTTools` and successful linkage against the selected ORC runtime test library.
