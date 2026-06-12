# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/plugin/CMakeLists.txt

## Purpose
This file defines the static library target that registers clang-include-fixer as a Clang plugin.

## Important APIs and Data Structures
It uses `add_clang_library` to build `clangIncludeFixerPlugin` from `IncludeFixerPlugin.cpp`, with explicit `LINK_LIBS` and `DEPENDS`.

## Control Flow
CMake compiles the plugin source and links it against Clang AST/basic/frontend/parse/sema/tooling components plus `clangIncludeFixer` and pthread support.

## Dependencies
It depends on generated OpenMP and driver option targets (`omp_gen`, `ClangDriverOptions`) and the include-fixer library.

## Integration Points
The target supplies plugin registration code that can be force-linked into Clang/plugin-capable binaries.

## Risks
Because this is a static library, plugin registration depends on linker retention; the source uses an anchor to help. Missing Sema or Parse link dependencies would break plugin construction.

## Test/Build Signals
The main signal is successful build of `clangIncludeFixerPlugin`. Runtime validation should load or link the plugin and confirm the `clang-include-fixer` plugin action is registered.
