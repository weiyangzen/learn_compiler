# Research: sources/llvm-project/lld/wasm/Relocations.cpp

## Purpose
`Relocations.cpp` scans live chunk relocations before final writing. It registers live type signatures, reports unsupported undefined/PIC relocation combinations, creates GOT entries when dynamic access is needed, and adds function table entries for table-index relocations.

## Important APIs/Data Structures
The public API is `scanRelocations(InputChunk *chunk)`. Helpers are `requiresGOTAccess`, `allowUndefined`, `reportUndefined`, and `addGOTEntry`. It operates on `Symbol`, `ObjFile`, `InputChunk`, wasm relocation records, `out.typeSec`, `out.elemSec`, `out.importSec`, and `out.globalSec`.

## Control Flow
`scanRelocations()` skips dead chunks, then iterates relocations. Type-index relocations register the input type with the output type section and mark the input type used. Symbol relocations are checked by kind: table relocations may add element-section entries, global-index relocations may require GOT entries, TLS memory relocations validate defined/TLS placement, PIC/import-dynamic relocation forms are rejected or converted to GOT requirements, and non-relocatable undefined symbols are diagnosed or converted to undefined stubs.

## Dependencies
The file depends on `Relocations.h`, `InputChunks`, `OutputSegment`, `SymbolTable`, and `SyntheticSections`. It uses wasm relocation constants and global writer synthetic section handles.

## Integration Points
The writer calls relocation scanning while building output synthetic sections. `SymbolTable::createUndefinedStub()` is used when undefined functions need callable validation stubs. `InputFiles.cpp` later uses `typeMap`, `typeIsUsed`, and GOT/table indices while applying relocations. `InputChunk::generateRelocationCode()` emits runtime relocation code for data relocations accepted here.

## Risks
PIC restrictions are subtle: some relocation encodings require absolute addresses and must be rejected. GOT access policy depends on shared/hidden/local/defined/import-dynamic/Bsymbolic state. Undefined symbol handling must respect import allowances and weak symbols. TLS relocations must not target non-TLS or non-TLS output segments in shared-memory mode.

## Test/Build Signals
Tests should cover every relocation family under static, PIC, shared, relocatable, and import-dynamic links; GOT generation for shared/imported symbols; TLS relocation errors; undefined symbol policy modes; function table entries; type-section registration; and weak undefined function stub generation.
