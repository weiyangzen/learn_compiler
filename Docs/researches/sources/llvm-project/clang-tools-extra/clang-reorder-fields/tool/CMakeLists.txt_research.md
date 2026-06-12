# Research: sources/llvm-project/clang-tools-extra/clang-reorder-fields/tool/CMakeLists.txt

## Purpose
This CMake file builds the standalone `clang-reorder-fields` executable.

## Important APIs and Data Structures
It uses `add_clang_tool`, `clang_target_link_libraries`, and `target_link_libraries`.

## Control Flow
The target compiles `ClangReorderFields.cpp`, links Clang Basic, Frontend, Rewrite, Serialization, Tooling, and ToolingCore, then links the local `clangReorderFields` library.

## Dependencies
It depends on the parent reorder-fields library and Clang rewrite/tooling infrastructure.

## Integration Points
This connects the reusable action implementation to the user-facing command-line tool.

## Risks
Without rewrite libraries, non-inplace output and file overwrite modes cannot apply replacements. The local library must be linked after Clang tool libraries for implementation symbols.

## Test/Build Signals
Successful `clang-reorder-fields` target build is the core signal. Runtime tests should exercise stdout mode and `-i` in-place mode.
