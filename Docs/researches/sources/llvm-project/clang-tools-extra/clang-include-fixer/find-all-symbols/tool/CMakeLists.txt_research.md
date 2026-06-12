# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/tool/CMakeLists.txt

## Purpose
This CMake file builds and installs the standalone `find-all-symbols` executable and its Python batch runner.

## Important APIs and Data Structures
It uses LLVM/Clang CMake helpers: `include_directories`, `add_clang_tool`, `clang_target_link_libraries`, `target_link_libraries`, and `install(PROGRAMS ...)`.

## Control Flow
The build first exposes the parent include directory, then compiles `FindAllSymbolsMain.cpp` into the tool. It links Clang AST, matcher, frontend, lexer, serialization, and tooling libraries plus local `findAllSymbols`. Finally, it installs `run-find-all-symbols.py` under the Clang data directory.

## Dependencies
The target depends on Clang frontend/tooling components and the local find-all-symbols library target.

## Integration Points
This is the build bridge from reusable library code to the executable used by users and editor workflows to generate YAML symbol databases.

## Risks
Missing link libraries surface as unresolved symbols in tool builds. The install component name ties packaging to `find-all-symbols`.

## Test/Build Signals
A successful build of target `find-all-symbols` and installation of the Python script are the primary signals. Runtime smoke tests should invoke the tool on a compilation database.
