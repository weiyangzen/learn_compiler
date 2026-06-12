# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/TestTU.cpp

## Purpose
This file implements `TestTU`, clangd's compact test translation-unit builder. It turns in-memory main/header code and compile flags into `ParseInputs`, parsed ASTs, collected header symbols/references, and memory indexes.

## Important APIs/Data Structures
Key methods are `TestTU::inputs`, `build`, `headerSymbols`, `headerRefs`, and `index`. Important support includes `MockFS`, `ParseInputs`, `ParseOptions`, `CompilerInvocation`, `ParsedAST`, `SymbolCollector`, `SymbolSlab`, `RefSlab`, `MemIndex`, and the local `TraverseHeadersToo` helper for collecting refs in headers.

## Control Flow
`inputs()` creates a mock filesystem, writes main/header files, configures compile commands and resource directory, and returns parser inputs. `build()` parses those inputs into a `ParsedAST`. `headerSymbols()` and `headerRefs()` configure `SymbolCollector` over the header-inclusive AST. `index()` combines symbols and refs into a `MemIndex`.

## Dependencies
It depends on `TestTU.h`, `Compiler.h`, `ParsedAST.h`, `TestFS.h`, `index/MemIndex.h`, `index/SymbolCollector.h`, include-cleaner record support, clang compiler invocation APIs, and LLVM filesystem/path helpers.

## Integration Points
`TestTU` is one of the central test harnesses for clangd AST, index, xref, completion, and type-hierarchy tests. It bridges short annotated source snippets to production parsing and indexing code.

## Risks
Defaults such as file names, resource directory, header naming, module cache setup, and command flags can influence many tests. Since `TestTU` hides parse setup, changes here can cause broad behavioral shifts across unrelated clangd unit tests.

## Test/Build Signals
Build signals include successful linkage against parser, compiler, and index support. Runtime signals are downstream tests successfully building ASTs, collecting header symbols/refs, and querying the generated memory index without missing virtual files or invalid command lines.
