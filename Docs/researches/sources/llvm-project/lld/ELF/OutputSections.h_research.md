# Research: sources/llvm-project/lld/ELF/OutputSections.h

## Purpose

This header declares the ELF output-section model used to assemble input sections, linker-script commands, relocation sections, compression state, and ELF section-header metadata into final output sections. It is the public contract for `OutputSections.cpp` and for other linker phases that need to record, finalize, sort, write, or inspect output sections.

## Important APIs/Data Structures

`CompressedData` stores the result of section compression: per-shard byte vectors, compression type, shard count, checksum, and original uncompressed size.

`OutputSection` is the central type. It derives from `SectionBase` and owns:

- ELF header fields such as `sectionIndex`, `size`, `offset`, `addr`, `shName`, `link`, `info`, `flags`, `type`, alignment, and entry size through the base class.
- Segment and relocation links such as `ptLoad` and `relocationSection`.
- Linker-script state including memory regions, address/alignment/LMA/subalignment expressions, PHDR names, filler bytes, constraints, and source location strings.
- Section command lists, input-section staging storage, CREL payload data, compression state, RELRO/overlay flags, and bookkeeping for orphan placement and expression use.

Important methods include `recordSection`, `commitSection`, `finalizeInputSections`, `finalize`, `writeTo`, `maybeCompress`, `checkDynRelAddends`, sorting helpers, `getFiller`, and `writeHeaderTo`.

`OutputDesc` wraps an `OutputSection` as a linker-script `SectionCommand`. `SectionClass` and `SectionClassDesc` represent `CLASS(name) { ... }` linker-script groupings used for non-contiguous-region placement.

Free functions expose priority computation, first/all input-section access, and ELF header-size calculation.

## Control Flow

The intended lifecycle is staged. `recordSection` records candidate input sections into command structures. `finalizeInputSections` converts staging lists to final input-section lists and commits attributes. Later phases call sorting, `finalize`, optional compression, and finally `writeTo`. The header also documents the special post-finalization path: new input sections must be inserted into an `InputSectionDescription` and then passed through `commitSection`.

## Dependencies

The header depends on `InputSection.h`, `LinkerScript.h`, common lld LLVM aliases, LLVM parallel task support, and standard arrays. From the listed subset, `ScriptParser.cpp` creates output-section descriptions and sets script fields, `Relocations.cpp` iterates output-section commands for thunks and no-cross-reference checks, and `OutputSections.cpp` implements all declared behavior.

## Integration Points

`OutputSection` is an integration hub between linker scripts, input section layout, synthetic sections, PHDR assignment, relocation emission, compression, and final file writing. `SectionClass` integrates with script parsing for `CLASS` references. The `commands` vector is especially important because both script-defined layout and orphan/default placement resolve to the same command representation.

## Risks

The type mixes transient and final state. `size` initially counts recorded input sections and later becomes the ELF `sh_size`, so callers must respect phase ordering. `sectionBases` should not be used after `finalizeInputSections`, and the header notes that late insertion requires a specific sequence. Script fields such as expressions, memory regions, and overlay flags can keep otherwise empty sections live. Compression and CREL fields alter final size and write behavior, so callers must not assume `size` is stable before finalization.

## Test/Build Signals

Compile-time template use covers `writeHeaderTo`, `writeTo`, `maybeCompress`, and `finalizeNonAllocCrel` instantiations in the implementation. Behavioral signals include linker-script section placement, orphan handling, `CLASS` spill behavior, `--emit-relocs`, CREL output, compressed debug/non-alloc sections, section sorting, filler output, PHDR flags, and dynamic relocation addend validation.
