# Research: sources/llvm-project/clang-tools-extra/clangd/index/StdLib.h

## Purpose
This header declares the standard-library indexing support used to warm clangd indexes with C and C++ library symbols.

## Important APIs/Data Structures
`StdLibLocation` stores canonical directory paths where standard-library headers were discovered. `StdLibSet` tracks the best indexed standard per language with atomic state. `indexStandardLibrary()` overloads build symbol slabs from a compiler invocation and filesystem. `getStdlibUmbrellaHeader()` generates the virtual include source.

## Control Flow
Callers use `StdLibSet::add()` to decide whether a given language/header-search configuration should trigger indexing. They then run `indexStandardLibrary()` and use `isBest()` before applying results.

## Dependencies
It depends on `Symbol.h`, `ThreadsafeFS`, LLVM `StringRef`, and forward declarations for Clang `CompilerInvocation`, `LangOptions`, and `HeaderSearch`.

## Integration Points
This API is used by dynamic-index update paths that can reuse an open file's compiler configuration. Its output becomes normal indexed symbols with `StdLib` origin.

## Risks
The API assumes the provided compiler invocation describes exactly one input and can be safely remapped to the umbrella header. The `StdLibSet` race described in comments means callers should follow the intended add-index-isBest pattern.

## Test/Build Signals
Tests can call the header-source overload to avoid depending on full real stdlib contents. Build signals include compatibility with Clang language-option and header-search APIs.
