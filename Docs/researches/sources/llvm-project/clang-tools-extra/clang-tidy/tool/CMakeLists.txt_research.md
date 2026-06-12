# Research: sources/llvm-project/clang-tools-extra/clang-tidy/tool/CMakeLists.txt

## Purpose
Defines build targets and install rules for the clang-tidy executable support library, the `clang-tidy` tool binary, and helper scripts.

## Important APIs/Data Structures
Declares `LLVM_LINK_COMPONENTS`, `LLVM_OPTIONAL_SOURCES`, static library target `clangTidyMain`, executable target `clang-tidy`, optional plugin support wiring, and install rules for `clang-tidy-diff.py` and `run-clang-tidy.py`.

## Control Flow
CMake first sets LLVM component dependencies and optional sources. It builds `clangTidyMain` from `ClangTidyMain.cpp`, linking `clangTidy` and all check libraries. It then builds the `clang-tidy` executable from `ClangTidyToolMain.cpp`, links required Clang libraries and check libraries, exports executable symbols when plugin support is enabled, and installs Python helper scripts.

## Dependencies
Depends on LLVM target/parser/support components, `clangTidy`, `${ALL_CLANG_TIDY_CHECKS}`, OpenMP generated headers via `omp_gen`, and `ClangDriverOptions`. Private Clang libraries include AST, ASTMatchers, Basic, Tooling, and ToolingCore.

## Integration Points
This file integrates the command-line frontend with the broader LLVM CMake build. The static `clangTidyMain` target allows the real executable entry point to stay small while making main logic available as a linkable unit.

## Risks
Missing check libraries or generated dependencies can produce link or build-order failures. Plugin support requires symbol export logic to match platform behavior. Install destinations differ for data scripts and bindir-renamed scripts.

## Test/Build Signals
The primary signal is successful LLVM/CMake configuration and build of `clangTidyMain` and `clang-tidy`, plus installation packaging checks for the helper scripts.
