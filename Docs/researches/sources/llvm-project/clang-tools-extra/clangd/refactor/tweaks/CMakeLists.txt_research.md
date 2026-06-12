# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/CMakeLists.txt

## Purpose
Defines the `clangDaemonTweaks` object library containing clangd tweak implementations.

## Important APIs/data structures
- `include_directories(${CMAKE_CURRENT_SOURCE_DIR}/../..)` exposes clangd include paths.
- `LLVM_LINK_COMPONENTS support` configures LLVM component linkage.
- `add_clang_library(clangDaemonTweaks OBJECT ...)` lists tweak source files and link dependencies.

## Control flow
CMake builds the listed tweak `.cpp` files into an object library rather than a normal static library. The comment explains this preserves global constructors used by tweak registry registration when executables include `$<TARGET_OBJECTS:obj.clangDaemonTweaks>`.

## Dependencies
Links against Clang AST/basic/format/lex/sema/tooling/syntax libraries plus clangd daemon/support libraries. Declares dependencies on `omp_gen` and `ClangDriverOptions`.

## Integration points
clangd executables or libraries must include the object files to activate registered tweaks. The source list includes files beyond this work item, so this file is also the central registration build manifest for the tweak subsystem.

## Risks
Because registration relies on global constructors, changing this from an object library or omitting object files can silently remove tweak availability. Adding a new tweak requires updating this list. Link dependency drift can break builds when tweak implementations add new Clang APIs.

## Test/build signals
The primary signal is a successful CMake/Ninja build of `clangDaemonTweaks` and downstream clangd targets. Runtime/code-action tests can catch missing registrations caused by source-list or object-link omissions.
