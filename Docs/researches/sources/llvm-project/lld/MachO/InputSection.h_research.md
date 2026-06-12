# Research: sources/llvm-project/lld/MachO/InputSection.h

## Purpose
`InputSection.h` declares the Mach-O input-section abstraction used after `InputFiles` has parsed raw sections and before output layout/writing. It models concat sections, cstring literal sections, and word literal sections with common APIs for size, offsets, liveness, relocations, symbols, and diagnostic locations.

## Important APIs/Data Structures
`InputSection` is the abstract base with kind dispatch, `getSize`, `empty`, file/segment/section accessors, `getFileSize`, `getOffset`, `getVA`, diagnostic helpers, `getRelocAt`, `isLive`, `markLive`, and `canonical`. It stores `isFinal`, `keepUnique`, `hasAltEntry`, `align`, `parent`, `data`, `relocs`, `symbols`, and the originating `Section`. `ConcatInputSection` adds whole-section liveness, ICF replacement/equivalence classes, coalesced weak tracking, call-site state, and `outSecOff`. `CStringInputSection` stores `StringPiece` records for per-literal liveness and dedup hashes. `WordLiteralInputSection` stores a power-of-two literal size and bit-vector liveness.

## Control Flow
The declared API lets later phases operate polymorphically. Concat sections are laid out by simple offset addition. CString sections split data into `StringPiece`s and translate offsets through merged literal output positions. Word literal sections map offsets through the merged literal output section. Inline helpers classify flags and section types, while named constants centralize Mach-O section names used throughout the linker.

## Dependencies
The header depends on `Config`, `Relocations`, `Symbols`, lld common allocation/LLVM aliases, LLVM arrays/bit vectors/cached strings, and Mach-O constants. It references `InputFile`, `OutputSection`, `Section`, `Relocation`, `Defined`, and `Symbol`, tying it directly to parsing, symbol resolution, and layout.

## Integration Points
All major Mach-O phases consume these declarations: input parsing creates instances, output-section assignment sets `parent` and offsets, dead stripping uses `isLive`/`markLive`, ICF uses `canonical` and `foldIdentical`, writer uses `writeTo`, cstring and word literal synthetic sections use literal APIs, and diagnostics use `getLocation`/`getSourceLocation`. The global `inputSections` vector is the canonical list of concat sections for layout and liveness traversal.

## Risks
The base class exposes mutable public fields for performance and cross-phase mutation, so invariants are implicit. `live` defaults depend on `config->deadStrip` at construction time. The `StringPiece` layout is size-sensitive and used at high volume. `hasAltEntry`, coalesced weak state, and ICF replacement alter whether sections and symbols appear in output. New section kinds must update all dispatch points in implementation files.

## Test/Build Signals
Compile coverage should catch missing virtual implementations and type changes. Behavioral tests should include dead-strip, cstring/word-literal merging, ICF, weak coalescing, alternate entries, and relocation offset translation. No build or tests were run for this research report.
