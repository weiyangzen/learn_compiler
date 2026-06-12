# Research: sources/llvm-project/lld/ELF/SyntheticSections.cpp

## Purpose

`SyntheticSections.cpp` implements most ELF sections that LLD creates instead of reading directly from input files. These include notes, `.interp`, `.bss`, `.eh_frame`, `.eh_frame_hdr`, GOT and PLT sections, dynamic sections, relocation sections, symbol and string tables, hash/version tables, debug indexes, merge-section outputs, ARM exception indexes, thunk sections, program/ELF header writing, memory-tag notes/descriptors, and the central `createSyntheticSections` construction routine.

## Important APIs and Data Structures

Top-level helpers include `createCommentSection`, `createInterpSection`, `addSyntheticLocal`, `splitSections`, `combineEhSections`, `writeEhdr`, `writePhdrs`, `hasMemtag`, `canHaveMemtagGlobals`, and `createSyntheticSections`.

`GnuPropertySection`, `BuildIdSection`, `BssSection`, `MemtagAndroidNote`, `PackageMetadataNote`, and `MemtagGlobalDescriptors` emit note, NOBITS, and AArch64 metadata sections. Build ID writing reserves a hash buffer that later code fills.

`EhFrameSection` deduplicates CIE records, filters live FDE records, lays out `.eh_frame`, applies relocations, and writes `.eh_frame_hdr` contents when present. `EhFrameHeader` computes compact FDE lookup table sizing and switches to 64-bit encodings when offsets exceed 32-bit range.

GOT and PLT classes include `GotSection`, `MipsGotSection`, `GotPltSection`, `IgotPltSection`, `PltSection`, `IpltSection`, `PPC32GlinkSection`, `IBTPltSection`, and `PPC64LongBranchTargetSection`. They allocate per-symbol auxiliary indexes, write target-specific entries through `ctx.target`, handle MIPS-specific GOT partitioning, and represent normal PLT, ifunc PLT, IBT/CET split PLT, and PPC long-branch tables.

`StringTableSection`, `SymbolTableBaseSection`, `SymbolTableSection<ELFT>`, `SymtabShndxSection`, `GnuHashTableSection`, and `HashTableSection` serialize string tables, static/dynamic symbol tables, extended section indexes, and dynamic-loader hash tables.

Dynamic-linking metadata is handled by `DynamicSection<ELFT>`, `DynamicReloc`, `RelocationBaseSection`, `RelocationSection<ELFT>`, Android packed relocation sections, and RELR sections. These produce `.dynamic`, `.rel[a].dyn`, `.rel[a].plt`, `.relr.dyn`, and authenticated RELR variants.

Versioning sections include `VersionDefinitionSection`, `VersionTableSection`, `VersionNeedSection<ELFT>`, and `addVerneed`, which coordinate `.gnu.version_d`, `.gnu.version`, and `.gnu.version_r`.

Debug and merge support includes `DebugNamesBaseSection`, `DebugNamesSection<ELFT>`, `GdbIndexSection`, `MergeSyntheticSection`, `MergeTailSection`, and `MergeNoTailSection`. These parse/merge DWARF accelerator data and merge SHF_MERGE input pieces with tail or no-tail string merging.

ARM and thunk support includes `ARMExidxSyntheticSection`, `ThunkSection`, and helpers for duplicate exidx entry removal and link-order dependencies.

## Control Flow

`createSyntheticSections<ELFT>` is the construction hub. It optionally creates `.interp` first, then appends synthetic sections to `ctx.inputSections` in an order relied on by later removal/layout logic. It creates static symbol/string tables unless stripped, BSS sections, target-specific sections, dynamic-linking sections for non-relocatable outputs, GOT/PLT/relocation sections, optional GNU property/debug/GDB sections, `.note.GNU-stack` for relocatable output, and final static table sections.

Before final layout, `splitSections<ELFT>` splits merge and EH input sections into pieces and pre-resolves defined symbols in merge sections to piece indexes. `combineEhSections` moves all EH input sections under the synthetic `.eh_frame` and, on ARM, replaces individual live `.ARM.exidx` input sections with the synthetic exidx table.

Each synthetic section follows the same broad lifecycle: construction sets ELF name/type/flags/alignment, population methods add entries or referenced input sections, `finalizeContents` or `updateAllocSize` computes final size/link/info metadata, and `writeTo` serializes bytes after addresses are assigned. Some sections, such as dynamic relocation and EH header sections, recompute or update size after address assignment because encodings or packed relocation sizes depend on final VAs.

Dynamic-section generation computes entries from current context state each time `computeContents` is called. It adds needed/shared-library tags, RPATH/RUNPATH, flags, relocation table pointers and sizes, PLT metadata, AArch64 feature/memtag tags, symbol/string/hash/version table tags, init/fini array and symbol hooks, MIPS/PPC target tags, and `DT_NULL`.

Relocation sections gather relocations in per-thread vectors, merge them, compute offsets/addends/symbol indexes, sort relative relocations first for `DT_REL[A]COUNT`, keep IRELATIVE relocations last, and serialize either REL or RELA records. RELR and Android packed relocation sections perform separate packing passes.

Symbol-table emission first finalizes ordering. `.dynsym` has no locals, may be reordered for GNU hash or MIPS GOT ABI requirements, and writes `dynsymIndex` back to each `Symbol`. `.symtab` partitions locals before globals and groups local symbols by input file. `SymbolTableSection<ELFT>::writeTo` then writes ELF symbol entries and handles COMMON, undefined, absolute, extended section indexes, MIPS flags, and microMIPS value-bit cleanup.

## Dependencies

This file includes many core LLD ELF modules: `SyntheticSections.h`, `Config.h`, `DWARF.h`, `EhFrame.h`, `InputFiles.h`, `LinkerScript.h`, `OutputSections.h`, `SymbolTable.h`, `Symbols.h`, `Target.h`, `Thunks.h`, and `Writer.h`. It also uses LLVM DWARF, ELF, endian, LEB128, parallel, time-profiler, hash, and ADT utilities.

The implementation depends heavily on `Ctx`: `ctx.arg` options, `ctx.in` synthetic section ownership, `ctx.out` output sections, `ctx.inputSections`, `ctx.objectFiles`, `ctx.sharedFiles`, `ctx.ehInputSections`, `ctx.symtab`, `ctx.symAux`, `ctx.target`, `ctx.script`, program headers, output buffer, and diagnostics.

Target hooks in `ctx.target` provide GOT/PLT header/entry writing, relocation application, target relocation constants, PLT sizes, GOT sizes, and architecture-specific section symbols.

## Integration Points

Writer and layout code call `createSyntheticSections`, add/populate entries during relocation scanning, finalize section sizes and metadata, assign addresses, and finally call `writeTo` for each live synthetic section.

`Symbols.cpp` and `Symbols.h` integrate through symbol address/size/preemptibility fields, GOT/PLT indexes in `ctx.symAux`, dynamic symbol indexes, and version IDs. `SymbolTable.cpp` supplies version-script and dynamic-list decisions that version and symbol-table sections serialize.

Input-file parsing feeds merge sections, EH sections, debug sections, ARM exidx sections, shared-file version definitions, and regular symbols that this file consumes. Linker-script output sections influence placement, section links, RELRO padding, `.interp` need, and `.data.rel.ro.bss` naming.

Dynamic loaders consume many sections written here: `.dynamic`, dynamic relocations, GOT/PLT, hash tables, symbol/version tables, GNU properties, memtag notes/descriptors, and `.interp`.

## Risks

This file is broad and order-sensitive. `createSyntheticSections` ordering affects `removeUnusedSyntheticSections`, linker-script matching, section links, RELRO layout, and dynamic tag addresses.

Many sections depend on final addresses. EH headers, ARM exidx, packed relocations, memtag descriptors, PPC branch tables, and RELR packing can require fixed-point layout iterations; stale sizes or premature removal can produce corrupt binaries.

Architecture-specific logic is dense. MIPS GOT layout, microMIPS symbol bits, PPC32/64 PLT and glink behavior, AArch64 BTI/PAC/MTE/auth relocation tags, ARM `.ARM.exidx`, SPARC writable PLT, and x86 IBT PLT all have ABI constraints.

Parallel processing is used for merge sections, debug indexes, relocation finalization, and sorting. Shared state must be partitioned or merged carefully to avoid nondeterminism and races.

Dynamic table generation calls `computeContents` in both finalize and write paths. Any side effect in that function, especially string-table insertion, must remain stable between calls.

Symbol-table ordering affects hash tables, dynamic relocation symbol indexes, MIPS ABI tags, and external tool behavior. Changes to ordering can break dynamic loader lookup or many golden-output tests.

## Test and Build Signals

Useful test signals include LLD ELF tests for dynamic linking, static linking, relocatable output, linker scripts, section headers, build IDs, GNU properties, `.interp`, `.dynamic`, GOT/PLT, ifunc, REL/RELA/RELR/Android packed relocations, version scripts, `.gnu.hash`, `.hash`, `.symtab`, `.dynsym`, `.symtab_shndx`, `.eh_frame`, `.eh_frame_hdr`, `.ARM.exidx`, debug names, GDB index, merge sections, memtag, and target-specific MIPS/PPC/AArch64/x86/SPARC behavior.

Build signals include compiling all ELF template instantiations for `ELF32LE`, `ELF32BE`, `ELF64LE`, and `ELF64BE`, assertion-enabled test runs for section lifecycle invariants, and output inspection with `llvm-readelf`/`llvm-objdump` to validate section sizes, links, flags, dynamic tags, relocations, symbol indexes, version records, and architecture-specific encodings.
