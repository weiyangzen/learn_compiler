# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/tool/CMakeLists.txt

## Purpose
This CMake file builds the standalone `clang-include-fixer` executable and installs editor integration files.

## Important APIs and Data Structures
It uses `add_clang_tool`, `clang_target_link_libraries`, `target_link_libraries`, and `install(FILES ...)`.

## Control Flow
The build includes the parent directory, compiles `ClangIncludeFixer.cpp`, links Clang basic/format/frontend/rewrite/serialization/tooling components, and links local `clangIncludeFixer` and `findAllSymbols`. It installs the Emacs and Vim integration scripts.

## Dependencies
The target depends on Clang Tooling, Format, Rewriter, and the include-fixer/find-all-symbols libraries.

## Integration Points
This is the executable entry point consumed by users and by `clang-include-fixer.el`/`.py`.

## Risks
Editor integrations rely on the installed script paths and executable name. Missing `findAllSymbols` linkage would break fixed/YAML symbol record handling.

## Test/Build Signals
Target build and installation of `clang-include-fixer.el` and `clang-include-fixer.py` are the build signals. Runtime smoke tests should cover normal, stdin, query, and insert-header modes.
