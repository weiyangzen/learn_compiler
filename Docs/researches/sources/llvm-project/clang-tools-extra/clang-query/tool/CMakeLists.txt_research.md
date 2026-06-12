# Research: sources/llvm-project/clang-tools-extra/clang-query/tool/CMakeLists.txt

## Purpose
This CMake file builds the standalone `clang-query` executable.

## Important APIs and Data Structures
It uses `include_directories`, `add_clang_tool`, `clang_target_link_libraries`, and `target_link_libraries`.

## Control Flow
The target compiles `ClangQuery.cpp`, links Clang AST/matcher/basic/dynamic matcher/frontend/serialization/tooling libraries, and links the local `clangQuery` library.

## Dependencies
It depends on the parent `clangQuery` target and Clang Tooling plus dynamic AST matcher support.

## Integration Points
This is the build bridge from query parser/runtime library to the interactive command-line tool.

## Risks
Interactive use also requires line editor support from the parent library. Link omissions would surface in matcher parsing or AST building paths.

## Test/Build Signals
Successful `clang-query` target build is the main signal. Tool tests should run `-c`, `-f`, preload, and interactive completion paths where available.
