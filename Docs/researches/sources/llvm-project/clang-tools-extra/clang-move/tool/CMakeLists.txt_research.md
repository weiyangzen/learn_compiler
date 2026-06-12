# Research: sources/llvm-project/clang-tools-extra/clang-move/tool/CMakeLists.txt

## Purpose
This CMake file builds the standalone `clang-move` executable.

## Important APIs and Data Structures
It uses `include_directories`, `add_clang_tool`, `clang_target_link_libraries`, and `target_link_libraries`.

## Control Flow
The executable is compiled from `ClangMove.cpp`, linked against Clang AST/matcher/basic/format/frontend/rewrite/serialization/tooling libraries, and linked to the local `clangMove` library.

## Dependencies
It depends on the parent `clangMove` target and Clang Tooling/Rewriter/Format components.

## Integration Points
This file connects the library implementation in `Move.cpp` to the user-facing command.

## Risks
The tool requires both rewrite and formatting libraries. Missing parent include directories would break `#include "Move.h"`.

## Test/Build Signals
Successful `clang-move` target build is the core signal. Runtime tests should invoke the binary with a compilation database and validate changed files or `-dump_result`.
