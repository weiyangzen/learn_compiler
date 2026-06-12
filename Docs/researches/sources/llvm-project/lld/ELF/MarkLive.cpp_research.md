# Research: sources/llvm-project/lld/ELF/MarkLive.cpp

## Purpose
`MarkLive.cpp` implements lld ELF's `--gc-sections` mark phase. It starts from GC roots, follows relocation and metadata edges, marks reachable sections and merge pieces live, optionally tracks why a symbol is live, updates needed shared libraries, and can report discarded sections.

## Important APIs/Data Structures
- `LiveItem` is a variant of `InputSectionBase *`, `Symbol *`, or section-offset pair; `LiveReason` stores a proximate reason and description for `--why-live`.
- `MarkLive<ELFT, TrackWhyLive>` owns the liveness queue, C-identifier section map for `__start_/__stop_` symbols, optional `whyLive` DAG, and methods `run`, `mark`, `markParallel`, `resolveReloc`, `scanEhFrameSection`, `enqueue`, `markSymbol`, and `printWhyLive`.
- `getAddend` overloads read addends for REL, RELA, and CREL.
- `isReserved` identifies loader/runtime-root sections such as init/fini arrays, notes outside groups, `.init`, `.fini`, `.jcr`, ctors, and dtors.
- `processSectionEdges` is the parallel edge walker used by `markParallel`.
- `elf::markLive<ELFT>` is the public template entry point with explicit instantiations for all ELF variants.

## Control Flow
If GC is disabled, the function only marks needed DSOs when shared symbols are used by regular objects. If GC is enabled, all input sections are first marked dead. `MarkLive::run` marks exported symbols, entry/init/fini symbols, `--undefined` symbols, linker-script references, ARM CMSE symbols, EH-frame roots, retained/reserved/KEEP sections, and start/stop C identifier section roots. The mark loop then processes live-section relocation edges, dependent sections, and section-group links until no new sections are found. Without `--why-live`, a parallel level-synchronized traversal uses atomic updates for section liveness and merge-piece live bits. With `--why-live`, a serial traversal records the first reason chain for explainable diagnostics. Finally, shared libraries with non-weak used shared symbols are marked needed and optionally dead sections are printed.

## Dependencies
The implementation depends on `InputFiles.h`, `InputSection.h`, `LinkerScript.h`, `SymbolTable.h`, `Symbols.h`, `SyntheticSections.h`, `Target.h`, lld string helpers, LLVM variant dense-map support, STL extras, parallel utilities, time profiling, and ELF/endian constants.

## Integration Points
Relocation edges use `InputSectionBase::relsOrRelas` and `InputFile::getRelocTargetSym`. EH-frame liveness uses `EhInputSection::rels`, `cies`, and `fdes`. Linker scripts provide `shouldKeep` and `referencedSymbols`. Section groups and `dependentSections` keep related metadata together. Merge sections receive per-piece liveness through `SectionPiece::live`. Shared library dependency emission reads `SharedFile::isNeeded` after this pass. Writer later drops sections whose `partition` remains zero.

## Risks
The parallel path uses atomic reinterpretation of `partition` and merge-piece liveness storage, so layout and type assumptions are delicate. `--why-live` intentionally uses a serial path to record deterministic reason chains. EH-frame scanning must avoid treating FDE function references as roots while still retaining personality and LSDA references. C-identifier start/stop retention depends on `-z start-stop-gc` and glibc compatibility exceptions. Section group and SHF_LINK_ORDER handling can retain or discard metadata incorrectly if edge rules change.

## Test/Build Signals
Signals include `--gc-sections` root tests, `--why-live` reason output, SHF_GNU_RETAIN, KEEP scripts, `__start_`/`__stop_` behavior with `-z start-stop-gc`, `.eh_frame` personality/LSDA tests, section group tests, SHF_LINK_ORDER metadata GC, merge-section piece liveness, shared-library `isNeeded` pruning, `--print-gc-sections`, and parallel build/test runs that exercise race-prone traversal.
