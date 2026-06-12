# Research: sources/llvm-project/clang-tools-extra/clang-tidy/tool/ClangTidyToolMain.cpp

## Purpose
Provides the process entry point for the `clang-tidy` executable.

## Important APIs/Data Structures
Defines `int main(int argc, const char **argv)` and calls `clang::tidy::clangTidyMain(argc, argv)`.

## Control Flow
All command-line behavior is delegated immediately to `clangTidyMain`. The return value from that function becomes the process exit code.

## Dependencies
Includes `ClangTidyMain.h`. Linking depends on the `clangTidyMain` static library and clang-tidy libraries configured in the tool CMake file.

## Integration Points
This file is the executable wrapper used by `add_clang_tool(clang-tidy ...)`. It keeps the real driver logic reusable and testable outside the literal `main()` symbol.

## Risks
There is little local risk. Any mismatch between the declared and linked `clangTidyMain` implementation causes build or link failure.

## Test/Build Signals
Successful build of the `clang-tidy` executable validates this wrapper. Runtime behavior is covered by tests of `ClangTidyMain.cpp`.
