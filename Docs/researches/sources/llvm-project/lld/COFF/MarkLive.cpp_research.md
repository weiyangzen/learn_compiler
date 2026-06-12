# Research: sources/llvm-project/lld/COFF/MarkLive.cpp

## Purpose
`MarkLive.cpp` implements the COFF mark phase used by section garbage collection. It marks chunks and import-library members reachable from initially live sections and configured GC root symbols so unreachable COMDAT chunks can be ignored by the writer.

## Important APIs and Data Structures
The exported API is `markLive(COFFLinkerContext &ctx)`. It works with `Symbol`, `Defined`, `DefinedRegular`, `DefinedImportData`, `DefinedImportThunk`, `SectionChunk`, `ImportFile`, and a `SmallVector<SectionChunk *, 256>` worklist.

## Control Flow
The pass starts by pushing all already-live non-DWARF `SectionChunk`s from `ctx.driver.getChunks()` onto a worklist; COMDAT sections are dead by default, and DWARF sections are not allowed to keep other sections alive. A local `enqueue` helper marks newly discovered chunks live and pushes them once. A local `addSym` helper maps defined regular symbols to their chunks, import data and import thunks to their `ImportFile::live` state, and import-check exit thunks back to symbols. The pass seeds additional roots from `ctx.config.gcroot`, then repeatedly pops chunks and follows relocation symbols, associative children, and EC entry thunks.

## Dependencies
The file depends on `Chunks`, `COFFLinkerContext`, `Driver`, and `Symbols`, plus LLVM casting utilities through included headers.

## Integration Points
This pass runs before later layout and writing so dead COMDAT chunks and unused import members can be ignored. It influences `ImportFile::live`, `SectionChunk::live`, relocation reachability, associative COMDAT retention, EC entry thunk retention, and later map/PDB output.

## Risks
Missing a root or traversal edge can produce invalid binaries by discarding needed code, data, imports, associative metadata, or EC entry thunks. Over-marking reduces GC effectiveness but is safer. DWARF is intentionally excluded from traversal despite being live, so changing that behavior could make debug-only references retain code unexpectedly.

## Test and Build Signals
Tests should cover `/opt:ref`, configured GC roots, initially live non-COMDAT sections, associative COMDATs, import liveness, EC entry thunks, DWARF non-traversal, and dead-section removal. Build failures typically follow symbol/chunk API changes.
