# Research: sources/llvm-project/lldb/tools/darwin-debug/CMakeLists.txt

## Purpose

This CMake file defines the Darwin-only `darwin-debug` launch helper and embeds a special Mach-O segment that debugserver recognizes when handling suspended exec launches.

## Important APIs and Data Structures

- `CMAKE_EXE_LINKER_FLAGS` is extended with `-Wl,-sectcreate,ExecExtraSuspend,ExecExtraSuspend,/dev/null`.
- `add_lldb_tool(darwin-debug ADD_TO_FRAMEWORK darwin-debug.cpp)` creates and packages the helper tool.

## Control Flow

CMake first appends a linker flag that creates an `ExecExtraSuspend` segment from `/dev/null`. It then declares the `darwin-debug` executable and marks it for inclusion in the LLDB framework.

## Dependencies

The file depends on Darwin linker support for `-sectcreate`, LLDB's CMake tool macro, and `darwin-debug.cpp`. It is added only from the parent tools CMake when `CMAKE_SYSTEM_NAME` matches Darwin.

## Integration Points

The emitted segment is an integration contract with debugserver: debugserver can detect that this helper will exec a target that starts suspended and needs an extra resume. Framework inclusion makes the helper available to LLDB installations.

## Risks

The linker flag mutates `CMAKE_EXE_LINKER_FLAGS` for the directory scope and is Darwin-specific. If applied outside Darwin or with a linker that does not support `-sectcreate`, builds fail. Removing the special segment would break debugserver's launch-state expectations.

## Test and Build Signals

Signals include successful Darwin builds of `darwin-debug`, presence of the `ExecExtraSuspend` segment in the resulting Mach-O, and debugserver launch tests that require the helper to start an inferior stopped at entry without losing resume accounting.
