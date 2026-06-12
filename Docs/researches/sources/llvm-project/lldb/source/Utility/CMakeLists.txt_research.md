# Research: sources/llvm-project/lldb/source/Utility/CMakeLists.txt

## Purpose
This CMake file defines the `lldbUtility` library and enumerates the source files that make up LLDB's low-level utility layer. It is the build integration point for the listed Utility `.cpp` files and related helpers.

## Important APIs/data structures
The central build API is `add_lldb_library(lldbUtility NO_INTERNAL_DEPENDENCIES ...)`. The file list includes the requested sources such as `ArchSpec.cpp`, `Args.cpp`, `Broadcaster.cpp`, `DataExtractor.cpp`, `FileSpec.cpp`, `Listener.cpp`, and `Log.cpp`, along with additional Utility sources outside this work item.

## Control flow
CMake evaluates the `add_lldb_library` call during configuration, registers all listed source files as compilation units for `lldbUtility`, and attaches the library to the LLDB build graph. `NO_INTERNAL_DEPENDENCIES` signals that this library is intended to avoid depending on other LLDB component libraries.

## Dependencies
The file depends on LLDB's CMake helper macros, especially `add_lldb_library`, supplied by the surrounding LLDB build system. Individual source dependencies are expressed by includes in the `.cpp` files rather than here.

## Integration points
Every source in this list becomes available to LLDB components that link against `lldbUtility`. Adding, removing, or renaming a Utility implementation file generally requires updating this CMake list.

## Risks
The main risk is build drift: a source file can exist but not be compiled, or a deleted file can remain listed and break configuration. Because `lldbUtility` is foundational, accidental dependency expansion can create cycles or layering violations.

## Test/build signals
The strongest signal is configuring and building LLDB with this CMake file. Link failures reveal missing sources or symbols; layering failures can appear when Utility code starts depending on higher-level LLDB libraries.
