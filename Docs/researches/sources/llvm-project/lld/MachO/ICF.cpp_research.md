# Research: sources/llvm-project/lld/MachO/ICF.cpp

## Purpose
Implements Mach-O Identical Code Folding and related literal folding. It groups equivalent input sections, compares relocation graphs to convergence, optionally preserves address significance with safe thunks, and folds duplicate sections.

## Important APIs and Data Structures
The internal `ICF` class owns a copy of foldable `ConcatInputSection *` values, pass counters, repeat flags, and diagnostic counters. Core methods include `equalsConstant()`, `equalsVariable()`, `segregate()`, `forEachClass()`, `applySafeThunksToRange()`, and `run()`. Global helpers include `markSymAsAddrSig()`, `markAddrSigSymbols()`, `getBodyForThunkFoldedSym()`, and `foldIdenticalSections()`.

## Control Flow
`foldIdenticalSections()` selects foldable sections, assigns unique IDs to ineligible sections, removes embedded addends for selected literal sections, hashes foldable data, and runs `ICF`. `ICF::run()` refines initial hashes with relocation referent hashes, sorts by class, segregates by constant properties, repeatedly segregates by variable relocation equivalence until stable, applies safe thunks if requested, then folds every non-master section into the first equivalent section. Address-significance marking either reads addr-sig relocations or marks all object-file symbols when no addr-sig section exists.

## Dependencies
Depends on concat output sections, config, input sections, symbol table, symbols, target safe-thunk hooks, common linker context allocation, LLVM parallel utilities, time profiler, and xxhash.

## Integration Points
`Driver.cpp` invokes this after dead stripping and literal folding. `ConcatOutputSection.cpp` and target implementations provide synthetic thunk sections and branch targets. Writer and symbol-table code observe folded replacements and thunk-fold kinds.

## Risks
Eligibility is subtle: code, CFStrings, class refs, selector refs, gcc except tables, keepUnique flags, alternate entries, omitted sections, and section flags all affect folding. Safe-thunk mode mutates sections by adding synthetic thunks and relocating symbols to offset zero. Relocation equality must distinguish dylib/undefined/absolute/literal/concat referents correctly. Parallel class processing depends on stable shard boundaries.

## Test and Build Signals
Tests should cover safe/all ICF, safe-thunk ICF, addr-sig presence and absence, unwind-entry equivalence, CFString-only dedup, embedded-addend removal, selector/class refs, folded symbol metadata, and deterministic output under parallel processing.
