# Research: sources/llvm-project/clang-tools-extra/clang-apply-replacements/CMakeLists.txt

## Purpose
This CMake file builds the reusable `clangApplyReplacements` static library and adds the command-line tool subdirectory.

## Important APIs/data structures
It sets `LLVM_LINK_COMPONENTS` to `Support`, declares `clangApplyReplacements` from `lib/Tooling/ApplyReplacements.cpp`, depends on `ClangDriverOptions`, links Clang AST/basic/rewrite/tooling libraries, and adds include directories.

## Control flow
CMake configures link components, creates the library, links private dependencies, adds include search paths for this source and `include`, then descends into `tool`.

## Dependencies
It depends on Clang library CMake helpers and Clang tooling/refactoring components.

## Integration points
The library backs the `clang-apply-replacements` executable and exposes headers under `include/clang-apply-replacements`.

## Risks
The library is static, so consumers must link all required Clang components. Include path changes can break the tool's public header include.

## Test/build signals
Successful build produces `clangApplyReplacements` and enables the tool target to link against it.
