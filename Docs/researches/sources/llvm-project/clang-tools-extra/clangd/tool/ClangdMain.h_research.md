# Research: sources/llvm-project/clang-tools-extra/clangd/tool/ClangdMain.h

## Purpose
`ClangdMain.h` declares the clangd process entry function used by the standalone tool wrapper.

## Important APIs/Data Structures
The only API is `int clangdMain(int argc, char *argv[])` in namespace `clang::clangd`. The header contains only an include guard and namespace declarations; it intentionally exposes no implementation details or option structures.

## Control Flow
There is no runtime control flow in the header. Consumers include it and call `clangdMain()` with the process argument vector, deferring all initialization and server execution to `ClangdMain.cpp`.

## Dependencies
The header has no includes and depends only on the C/C++ declaration of `char`. Its ABI contract is the integer process-style return code.

## Integration Points
`ClangdToolMain.cpp` includes this header and forwards `main()` to `clang::clangd::clangdMain()`. Separating the declaration allows alternate entry wrappers or platform-specific launchers to reuse the same clangd startup implementation.

## Risks
The surface is deliberately small; risks are mainly signature drift between the declaration and implementation, namespace mismatch, or callers passing an argument vector whose lifetime does not cover the call.

## Test/Build Signals
Successful compilation of `ClangdToolMain.cpp` and linkage against the object defining `clangdMain()` validate this header. Runtime behavior is validated indirectly by any clangd executable startup or `--check` invocation.
