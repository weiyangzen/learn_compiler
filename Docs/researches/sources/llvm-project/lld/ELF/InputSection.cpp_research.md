# Research: sources/llvm-project/lld/ELF/InputSection.cpp

## Purpose
`InputSection.cpp` implements the behavior declared in `InputSection.h`: section construction, compressed content handling, offset/VA translation, relocation decoding and application, non-alloc debug relocation rules, split-stack prologue adjustment, `.eh_frame` splitting, SHF_MERGE piece splitting, and template instantiations for all ELF classes.

## Important APIs/Data Structures
- `toStr(Ctx &, const InputSectionBase *)` and stream operators build diagnostic names for sections and source/object locations.
- `InputSectionBase` constructors normalize alignment, strip group/info-link flags where appropriate, parse `SHF_COMPRESSED`, and store content.
- `relsOrRelas<ELFT>` returns REL, RELA, or CREL relocations; when a caller cannot handle CREL, it decodes CREL to a cached synthetic RELA-form input section.
- `SectionBase::getOffset`, `getVA`, and `getOutputSection` handle regular, synthetic, spill, output, merge, and EH-frame section kinds.
- `InputSectionBase::getRelocTargetVA` is the central relocation-expression evaluator for ABS, PC-relative, GOT/PLT, TLS, MIPS GOT, PPC64 TOC/call, AArch64/LoongArch page, RISC-V indirect, TLSDESC, and size expressions.
- `InputSection::copyRelocations`, `relocateNonAlloc`, `relocate`, and `writeTo` implement relocation section copying, non-alloc section patching, alloc section delegation to target code, decompression, and content emission.
- `EhInputSection::split`/`preprocessRelocs` and `MergeInputSection::splitIntoPieces` produce piece records for EH-frame and mergeable data.

## Control Flow
During parsing, sections are created with normalized flags and possible compression metadata. Later code obtains relocation views via `relsOrRelas`, optionally decoding CREL. Address assignment sets parent/output offsets, then `writeTo` copies or decompresses content and dispatches relocation work. For `SHT_REL[A]` and `SHT_GROUP` under relocatable or emitted-relocation links, specialized copying rewrites symbol indexes, section indexes, and addends. Non-alloc sections are relocated directly with special tombstone behavior for discarded debug references. Merge and EH-frame sections are split before layout so later phases can discard, merge, or print pieces.

## Dependencies
This implementation depends on configuration, file and symbol types, output sections, synthetic sections, target relocation hooks, symbol table indexes, DWARF diagnostics, LLVM compression, endian helpers, LEB128 utilities, and xxhash. It uses target-specific relocation constants and helpers extensively.

## Integration Points
The writer calls `InputSection::writeTo` to materialize output bytes. `TargetInfo` supplies relocation expressions, implicit addends, relocation writers, split-stack prologue rewriting, and alignment synthesis. `LinkerScript` and output sections rely on `getOffset`/`getVA` for expressions and layout. `MarkLive` uses `relsOrRelas`, section groups, and dependent sections. `MapFile` uses EH-frame and merge parent-offset behavior for reporting. ICF uses `replace`, `repl`, and `eqClass`.

## Risks
Relocation expression handling is broad and target-sensitive; adding a relocation expression without updating `getRelocTargetVA` or non-alloc handling can cause wrong code or linker crashes. Debug tombstone policy is subtle and intentionally compatibility-driven. CREL fallback decoding mutates cached section state. Compressed content is lazily decompressed into thread-local storage and changes `content_`. EH-frame parsing rejects malformed records and lacks support for very large CIE/FDE length encoding. Merge-piece splitting assumes content invariants such as null termination and record-size divisibility.

## Test/Build Signals
Relevant signals include relocation tests across all supported ELF machines, debug tombstone and discarded-section diagnostics, compressed zlib/zstd section tests, `--emit-relocs` and `-r` tests, MIPS/PPC/AArch64/RISC-V/LoongArch target suites, split-stack tests, `.eh_frame` parsing and GC tests, merge-string tests, ICF tests, and template instantiation builds for `ELF32LE`, `ELF32BE`, `ELF64LE`, and `ELF64BE`.
