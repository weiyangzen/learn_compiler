# Research: sources/llvm-project/lldb/source/Plugins/Process/AIX/CMakeLists.txt

## Purpose
Builds LLDB's native AIX process plugin sources.

## Important APIs/data structures
`add_lldb_library(lldbPluginProcessAIX)`, AIX process/thread/register sources, `LINK_COMPONENTS Support`, `LINK_LIBS`, and `target_compile_definitions(... -D_ALL_SOURCE)`.

## Control flow
CMake groups the AIX native process implementation, links it against LLDB host/target/symbol/utility/POSIX process helpers, and enables AIX feature definitions needed by system headers.

## Dependencies
Depends on LLDB CMake macros, LLVM Support, POSIX process utility code, and AIX system header compatibility via `_ALL_SOURCE`.

## Integration points
Included from the parent Process CMake file only on AIX systems, adding native process support for the platform.

## Risks
The source list is architecture-sensitive because the ppc64 register file is guarded by host preprocessor checks. Missing `_ALL_SOURCE` can hide AIX APIs required by ptrace and process control.

## Test/build signals
Successful AIX builds of `lldbPluginProcessAIX` and link resolution against LLDB process utility libraries are the main signals.
