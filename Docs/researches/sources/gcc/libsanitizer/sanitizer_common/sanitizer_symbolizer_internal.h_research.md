# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer_internal.h

## Purpose
This header declares internal helper APIs and abstract base classes used by concrete symbolizer implementations. It is the internal protocol layer between the `Symbolizer` manager and specific symbolization tools or subprocess wrappers.

## Important APIs/Data Structures
Parsing helpers include `ExtractToken`, `ExtractInt`, `ExtractUptr`, `ExtractTokenUpToDelimiter`, and `DemangleSwiftAndCXX`. The main abstraction types are `SymbolizerTool`, `SymbolizerProcess`, and `LLVMSymbolizer`; parser entry points `ParseSymbolizePCOutput`, `ParseSymbolizeDataOutput`, and `ParseSymbolizeFrameOutput` standardize the external textual protocol.

## Control Flow
`SymbolizerTool` defines a fallback-chain interface where a request is offered to each tool until one succeeds. `SymbolizerProcess` encapsulates request/response I/O with an external subprocess, while `LLVMSymbolizer` formats commands and parses llvm-symbolizer-style responses into runtime data structures.

## Dependencies
It depends on file I/O abstractions, symbolizer/public data types, vectors, and common allocation. Subclasses are expected to provide platform-specific subprocess startup and output-termination detection.

## Integration Points
`sanitizer_symbolizer_libcdep.cpp` implements many of these declarations, while other files provide platform-specific `PlatformInit` and subprocess startup details. Any additional symbolizer tool must conform to this header's `SymbolizerTool` contract.

## Risks
The base classes use `UNIMPLEMENTED()` rather than pure virtuals, so misuse is caught only at runtime. The textual protocol parsers assume a specific line-oriented format; if external tools change output shape, symbolization can silently degrade or fail.

## Test/Build Signals
Good tests exercise parser robustness on edge cases like unknown symbols, inline frames, and optional fields. Tool-chain tests should also confirm fallback ordering and subprocess restart behavior.
