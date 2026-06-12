# Research: sources/llvm-project/lldb/tools/darwin-mte-launcher/CMakeLists.txt

## Purpose

This CMake file defines the `darwin-mte-launcher` helper tool used when LLDB is built with Darwin Memory Tagging Extension support.

## Important APIs and Data Structures

- `add_lldb_tool(darwin-mte-launcher darwin-mte-launcher.cpp ...)` declares the executable.
- `LINK_COMPONENTS Support` links LLVM Support for diagnostics used by the source file.

## Control Flow

CMake creates the `darwin-mte-launcher` target from `darwin-mte-launcher.cpp` and links LLVM Support. The parent tools CMake adds this subdirectory only on Darwin when `LLDB_ENABLE_MTE` is enabled.

## Dependencies

The file depends on LLDB's CMake tool macro, LLVM Support, and the parent `LLDB_ENABLE_MTE`/Darwin gating.

## Integration Points

The launcher supports Darwin MTE testing and execution flows by starting a program under spawn attributes that enable memory-tagging behavior. Its presence contributes to the `lldb-mte` feature exposed to shell tests when configured.

## Risks

If this tool is built without runtime support for the private spawn attribute used by the source file, it will compile but fail at runtime. CMake gating must stay aligned with the OS/toolchain availability of MTE launch support.

## Test and Build Signals

Signals include target creation only for Darwin MTE-enabled builds, successful LLVM Support linkage, and shell tests that require the `lldb-mte` feature being able to launch tagged-memory programs through the helper.
