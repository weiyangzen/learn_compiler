# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/DynamicTags.def

Source group: `group-006165-620dc1a005f1`
Grouped report: `Docs/researches/groups/group-006165-620dc1a005f1_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/DynamicTags.def`
- Purpose: X-macro database for ELF dynamic table tags, including generic, Android, GNU, Solaris, and architecture-specific entries.
- Important symbols/configuration: requires `DYNAMIC_TAG`; optional override macros for AArch64, Hexagon, MIPS, PPC, PPC64, RISC-V, SPARC, and marker tags; defines core tags (`NEEDED`, `RELA`, `RUNPATH`, etc.), RELR/CREL-related tags, versioning tags, and large MIPS-specific ranges.
- Dependencies: intended for repeated inclusion under different macro expansions; cleans up helper macros at the end.
- Integration role: centralizes numeric `DT_*` values for enum/string-table generation and avoids duplicated architecture-specific lists.
- Risks: values here are ABI constants for ELF tooling. Comments note experimental status for some entries (`CREL`, Android RELR), so downstream consumers must treat them carefully for compatibility.
- Study notes: the split between `DYNAMIC_TAG`, `*_DYNAMIC_TAG`, and `DYNAMIC_TAG_MARKER` is the key design point; it lets consumers preserve architecture/marker distinctions when generating code.
