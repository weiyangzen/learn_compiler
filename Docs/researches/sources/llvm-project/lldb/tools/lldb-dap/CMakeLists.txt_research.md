# Research: sources/llvm-project/lldb/tools/lldb-dap/CMakeLists.txt

## Purpose

`CMakeLists.txt` defines the shared `lldbDAP` object library used by the `lldb-dap` tool and DAP unit tests.

## Important APIs and Data Structures

- `add_lldb_library(lldbDAP OBJECT ...)` lists core adapter, breakpoint, transport, protocol, variable, handler, and utility sources.
- Comments explain object-library use to avoid static LLVM component symbol collisions when `LLDB_EXPORT_ALL_SYMBOLS` is ON.
- Adds public include directories for current source and binary dirs.
- Optionally defines `LLDB_DAP_WELCOME_MESSAGE`.
- Adds the `tool` subdirectory.

## Control Flow

CMake compiles the adapter sources into object files without declaring final link dependencies; each consumer supplies its own link libraries/components. Xcode precompiled headers are disabled for this target because of generator issues.

## Dependencies

Depends on LLDB CMake infrastructure, all listed source files, generated/binary include paths, and optional configuration variables.

## Integration Points

Provides the object-code core consumed by the `lldb-dap` executable and tests, including the files in this work item: breakpoints, client launcher, and command plugins.

## Risks

Missing a source from the object list excludes it from both tool and tests. Because dependencies are intentionally not transitive, consumers must keep their link lists correct. Object libraries can hide link issues until final consumer targets build.

## Test and Build Signals

Build signals include successful `lldbDAP` object compilation, Xcode generator compatibility, optional welcome message definition, and successful final linkage by the tool/tests.
