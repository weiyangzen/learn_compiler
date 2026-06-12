# Research: sources/llvm-project/lld/wasm/MarkLive.cpp

## Purpose
`MarkLive.cpp` implements wasm `--gc-sections` as a mark phase. Starting from root symbols and retained objects, it follows relocations to mark reachable chunks and elements live. The writer later omits dead chunks and elements.

## Important APIs/Data Structures
The public API is `markLive()`. The internal `MarkLive` class owns a work queue of `InputChunk *` and implements `run`, `enqueue(Symbol *)`, `enqueue(InputChunk *)`, `enqueueInitFunctions`, `enqueueRetainedSegments`, `mark`, and `isCallCtorsLive`. It uses `InputChunk::live`, `InputElement::live`, `Symbol::markLive()`, object linking metadata init functions, and segment retain flags.

## Control Flow
`markLive()` exits if GC is disabled. Otherwise `MarkLive::run()` enqueues the entry symbol, no-strip/exported symbols, destructor support, init functions and retained segments from explicitly live object files, then calls `mark()`. The mark loop pops chunks and enqueues referenced symbols for all non-type relocations, except table relocations to stub functions. After traversal, `__wasm_call_ctors` is marked live if PIC requires it or any live init functions exist.

## Dependencies
The file depends on `Config`, `InputChunks`, `InputElement`, `SymbolTable`, and `Symbols`, plus LLVM wasm relocation constants and debug logging.

## Integration Points
`Driver.cpp` calls `splitSections()` before `markLive()` so mergeable pieces exist for symbol liveness. `Symbols.cpp::markLive()` propagates liveness to chunks, merge pieces, files, globals, tags, and tables. `OutputSections` and writer logic consume live bits when forming output. `Relocations.cpp` later scans only live chunks.

## Risks
Missing roots cause required code/data to be removed; extra roots reduce GC effectiveness. Constructors are special because synthetic `__wasm_call_ctors` has no relocations, requiring manual marking. Stub functions used for weak undefineds intentionally do not keep address-taken targets live via table relocations. Mergeable section piece liveness depends on symbols carrying correct offsets.

## Test/Build Signals
Tests should cover entry roots, exports/no-strip, constructors, PIC constructor behavior, retained segments, mergeable string pieces, weak undefined stubs, `--print-gc-sections`, globals/tags/tables removal messages, and disabled GC for relocatable output.
