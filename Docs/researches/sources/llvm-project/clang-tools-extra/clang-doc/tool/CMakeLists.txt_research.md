# Research: sources/llvm-project/clang-tools-extra/clang-doc/tool/CMakeLists.txt

## Purpose
Defines the `clang-doc` executable target and arranges installation/copying of HTML and Markdown assets needed at runtime.

## Important APIs/Data Structures
Uses `add_clang_tool(clang-doc ClangDocMain.cpp)`, links clang libraries and `clangDoc`/`clangDocSupport`, declares an `assets` list, and defines `copy_files_to_dst` plus `copy-clang-doc-assets`.

## Control Flow
CMake builds the executable, installs each asset under `${CMAKE_INSTALL_DATADIR}/clang-doc`, copies assets into the runtime share directory, creates a custom target for the copied outputs, and makes `clang-doc` depend on it.

## Dependencies
Depends on clang AST, matchers, basic, frontend, tooling, tooling core, clang-doc support/core libraries, and the asset files under `../assets`.

## Integration Points
`ClangDocMain.cpp` locates assets relative to the executable's installed share directory. Mustache generators depend on the exact filenames listed here matching `support/Utils.cpp`.

## Risks
Any asset renamed or added in `Utils.cpp` but not this list will fail at runtime despite compiling. The copy helper uses build-tree runtime layout assumptions. Nested `md/` asset paths must be preserved during install/copy.

## Test/Build Signals
CMake generation should produce `clang-doc` and `copy-clang-doc-assets`. Install/package tests should confirm all listed CSS, JS, and mustache files are available under the share directory.
