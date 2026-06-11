# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/ARM.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/ARM.def`
Purpose: ARM ELF relocation registry matching the ARM ABI 2.09-era naming surface plus later extensions.

Important symbols/configuration: classic ARM/Thumb branch and MOVW/MOVT relocations, SBREL/GOT/PLT forms, TLS descriptor and TLS model relocations, FDPIC-specific entries, and `R_ARM_IRELATIVE`.

Dependencies: only `ELF_RELOC`.

Integration role: shared source of ARM relocation constants for object handling and codegen/linker components.

Risks: the namespace is large, legacy-heavy, and mixes ARM/Thumb/TLS/FDPIC/gnu extensions; downstream logic must distinguish instruction encoding constraints from relocation names.

Study notes: this is one of the denser relocation lists. The large number of `THM_*` entries reflects Thumb-specific fixup handling.
