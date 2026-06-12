# Research: sources/llvm-project/lld/ELF/Writer.cpp

## Purpose

`Writer.cpp` is the main ELF output pipeline for LLD. It finalizes sections and symbols, creates and assigns program headers, drives thunk/relaxation/address-dependent fixed-point layout, assigns file offsets, validates section ranges, opens the output file, writes ELF headers and section contents, and backfills the build ID. It is the integration point where target hooks, synthetic sections, linker scripts, relocations, and output buffers become the final ELF file.

## Important APIs/data structures

The internal template `Writer<ELFT>` owns `Ctx &ctx`, the output `FileOutputBuffer`, a `ThunkCreator`, `fileSize`, and `sectionHeaderOff`. Its major methods are `run`, `finalizeSections`, `finalizeAddressDependentContent`, `sortSections`, `sortInputSections`, `sortOrphanSections`, `resolveShfLinkOrder`, `createPhdrs`, `assignFileOffsets`, `assignFileOffsetsBinary`, `setPhdrs`, `checkSections`, `openFile`, `writeHeader`, `writeSections`, `writeSectionsBinary`, `writeTrapInstr`, and `writeBuildId`.

Public functions implemented here include `writeResult<ELFT>`, `addReservedSymbols`, `includeInSymtab`, and `getSectionRank`. Supporting helpers define optional linker symbols, demote discarded/unneeded symbols, classify RELRO sections, order sections, remove unused synthetic sections, add PLT/IPLT marker symbols, add `__start_/__stop_` symbols, compute program-header flags, check overlaps, and compute build-ID hashes.

## Control flow

`writeResult` constructs `Writer<ELFT>` and calls `run`. `run` first calls `finalizeSections`, checks execute-only constraints, optionally compresses debug sections, allocates headers for linker scripts, removes empty load segments, assigns file offsets, finalizes program headers, emits map/memory reports, validates sections, opens the output, writes headers and sections, computes the build ID, commits the buffer, and may write an ARM CMSE import library.

`finalizeSections` defines reserved symbols, processes linker-script symbols, scans relocations, reports undefined symbols, adds PLT/IPLT symbols, populates static and dynamic symbol tables, builds MIPS GOTs, removes unused synthetic sections, sorts sections, creates the output-section list, creates program headers, finalizes synthetic sections, fixes alignments, then calls `finalizeAddressDependentContent`. The address-dependent loop assigns addresses, finalizes ARM exidx/link-order state, inserts thunks or runs target relaxation, handles errata patchers, updates size-changing synthetic sections, reassigns addresses until stable, finalizes target relaxation, checks image-base/alignment constraints, and erases unused spill sections.

After final layout, `assignFileOffsets` lays out alloc sections before non-alloc sections while preserving PT_LOAD address/offset congruence. `writeHeader` emits ELF/program/section headers. `writeSections` writes relocation sections first, then all other sections in parallel task groups, and optionally verifies dynamic relocation addends. `writeBuildId` hashes the completed file or writes explicit/random build IDs.

## Dependencies

The file includes nearly all ELF linker subsystems: errata fixers, section orderers, call graph sort, config, input files, linker script, map file, output sections, relocations, symbol table, synthetic sections, target hooks, filesystem, arrays, strings, LLVM hashing, parallelism, RNG, and time profiling. It depends heavily on `Ctx` state, `ctx.script`, `ctx.in` synthetic-section pointers, `ctx.out` header sections, and `ctx.arg` options.

## Integration points

`SyntheticSections.h` classes are finalized, sized, filtered, and written here. `TargetInfo` provides image base, trap instructions, thunk/relaxation hooks, and jump optimization. `Thunks.cpp` is invoked through `ThunkCreator`. Linker scripts drive section commands, symbol assignments, memory regions, PHDRS, orphan placement, and final conditions. Relocation scanning populates GOT/PLT/dynamic relocation sections before writing. `OutputSection` methods handle compression, section-header emission, content writing, and finalization.

## Risks

The highest risk is non-converging layout because thunks, relaxations, errata fixes, linker-script expressions, and address-dependent synthetic sections can all change sizes or addresses. Ordering is critical: scanning relocations before all symbol definitions, finalizing synthetic sections too early or too late, or assigning program headers before layout is stable can corrupt output. File-offset computation must avoid overlaps and overflow, especially with custom linker scripts. Removing unused synthetic sections must not remove sections later made non-empty by address-dependent logic. Parallel section writing must respect relocation-addend side effects.

## Test/build signals

Important signals include successful template instantiation for `ELF32LE`, `ELF32BE`, `ELF64LE`, and `ELF64BE`; LLD tests for linker-defined symbols, dynamic/static symbol tables, section sorting and orphan placement, linker scripts, PHDRS, RELRO/TLS/GNU stack/note segments, `--oformat binary`, build IDs, compressed debug sections, MIPS GOT, thunk insertion, target relaxation, execute-only checks, overlap diagnostics, map output, `-z separate-code`, and output-file size/offset edge cases.
