# Research: sources/llvm-project/lldb/tools/argdumper/CMakeLists.txt

## Purpose

This CMake file defines the `lldb-argdumper` helper tool. The tool is included in the LLDB framework and made a dependency of `liblldb`.

## Important APIs and Data Structures

- `add_lldb_tool(lldb-argdumper ADD_TO_FRAMEWORK ...)` declares the executable and framework inclusion.
- `argdumper.cpp` is the only source file.
- `LINK_COMPONENTS Support` links LLVM Support, needed for JSON and output helpers.
- `add_dependencies(liblldb lldb-argdumper)` ensures the helper is built with the LLDB library.

## Control Flow

CMake declares the tool target, associates its source file, links the LLVM Support component, and then adds an explicit dependency from `liblldb` to `lldb-argdumper`.

## Dependencies

The file depends on LLDB's CMake tool macro and LLVM Support. The `liblldb` dependency assumes the main LLDB library target exists in the enclosing build.

## Integration Points

`lldb-argdumper` is packaged into the LLDB framework and is available to LLDB runtime code that needs a helper process for argument serialization. Its build dependency from `liblldb` prevents packaging or runtime lookup from racing the executable build.

## Risks

If the framework inclusion or dependency is removed, LLDB may build successfully but fail at runtime when it expects the helper in framework resources. Linking only LLVM Support is minimal; future source changes using additional LLVM components would need CMake updates.

## Test and Build Signals

Signals include a built `lldb-argdumper` target, successful `liblldb` builds that include the dependency, and framework/resource packaging containing the helper. Runtime tests that launch with complex argument lists can indirectly validate this tool.
