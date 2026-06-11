# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_ppc64.cpp

Source group: `group-006332-235fce3fb8b3`
Grouped report: `Docs/researches/groups/group-006332-235fce3fb8b3_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_ppc64.cpp`
- Purpose: PPC64/PPC64LE ELF backend with TOC-centric GOT/PLT/TLS handling and endianness-parametric implementations.
- Important symbols/config: `.TOC.` / `__TOC__` constants and `ELFTOCBaseOffset` drive TOC base synthesis; `TLSInfoTableManager_ELF_ppc64` rewrites TLS-desc request edges into TOC-relative references; `buildTables_ELF_ppc64` constructs TOC header and merges `.got/.toc/.sdata/.sbss/.plt` into the synthesized TOC section.
- Dependencies: `ppc64.h`, `TableManager`, `DWARFRecordSectionSplitter`, `EHFrameSupportImpl`, generic ELF builder/generic linker.
- Integration role: builder maps RELA relocations to many PPC64 pointer/delta/TOC/call edge kinds, including local-entry offset adjustment for `R_PPC64_REL24`; linker adds EH-frame support, mark-live, post-prune TOC/GOT/PLT/TLS setup, and a post-allocation pass to define `.TOC.` as an absolute symbol.
- Risks: local-dynamic and local-exec TLS are rejected; `R_PPC64_PCREL_OPT` is ignored with TODO; several semantics depend on post-prune table building and post-allocation `.TOC.` definition, so pass order matters; assumes ELFv2 TOC layout with compatibility path for `.tocbss`.
- Study notes: this backend is dominated by TOC mechanics rather than simple GOT logic. Preexisting `.toc` blocks can already encode GOT entries and are registered before new ones are built.
