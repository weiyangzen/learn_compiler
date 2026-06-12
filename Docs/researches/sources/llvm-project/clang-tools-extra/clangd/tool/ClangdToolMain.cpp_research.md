# Research: sources/llvm-project/clang-tools-extra/clangd/tool/ClangdToolMain.cpp

## Purpose
`ClangdToolMain.cpp` is the minimal standalone executable entrypoint for clangd.

## Important APIs/Data Structures
It includes `ClangdMain.h` and defines `int main(int argc, char **argv)`. No local data structures are introduced.

## Control Flow
`main()` immediately returns `clang::clangd::clangdMain(argc, argv)`. All argument parsing, initialization, check mode, transport setup, server execution, and shutdown logic are delegated to `ClangdMain.cpp`.

## Dependencies
The file depends only on the `clangdMain()` declaration and the linked implementation object. It has no direct LLVM, Clang, or platform dependencies.

## Integration Points
This file connects the system executable entrypoint expected by the linker and OS to clangd's namespaced startup function. It is part of the tool target that links the larger clangd server implementation.

## Risks
The main risk is build/link configuration: if `ClangdMain.cpp` is omitted or the declaration changes, this wrapper fails to link or compile. Behavioral risk is intentionally minimized because it performs no logic of its own.

## Test/Build Signals
Successful construction of the clangd executable validates the wrapper. Runtime signals are identical to `clangdMain()`: help/version output, `--check` behavior, or normal LSP server startup.
