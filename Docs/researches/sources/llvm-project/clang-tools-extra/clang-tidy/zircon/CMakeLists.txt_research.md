# Research: sources/llvm-project/clang-tools-extra/clang-tidy/zircon/CMakeLists.txt

## Purpose
`zircon/CMakeLists.txt` defines the build target for the Zircon clang-tidy module.

## Important APIs/data structures
- `LLVM_LINK_COMPONENTS` includes `FrontendOpenMP` and `Support`.
- `add_clang_library(clangTidyZirconModule STATIC ...)` builds `ZirconTidyModule.cpp`.
- `LINK_LIBS` connects the module to `clangTidy`, `clangTidyFuchsiaModule`, and `clangTidyUtils`.
- `DEPENDS` lists generated OpenMP and driver option dependencies.
- `clang_target_link_libraries()` links private Clang AST, matcher, basic, and lexer libraries.

## Control flow
CMake configures a static clang library target, attaches library dependencies, generated dependencies, and private Clang component links.

## Dependencies
The file depends on LLVM/Clang CMake macros and on the Fuchsia clang-tidy module because the Zircon module registers a Fuchsia check under a Zircon name.

## Integration points
This target contributes the statically registered Zircon clang-tidy module to builds that include clang-tidy checks.

## Risks
The module is described in source as deprecated in LLVM 24, so downstream builds may eventually remove or replace it. Linkage depends on the Fuchsia module remaining available.

## Test/build signals
CMake configure and build of `clangTidyZirconModule` validate this file. Link failures would point to missing Fuchsia, utility, or Clang component dependencies.
