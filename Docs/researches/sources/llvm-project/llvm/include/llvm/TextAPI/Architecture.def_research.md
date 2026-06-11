# Research: sources/llvm-project/llvm/include/llvm/TextAPI/Architecture.def

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/TextAPI/Architecture.def`
Purpose: X-macro table enumerating Mach-O architectures known to TextAPI. Important configuration: each `ARCHINFO` row carries logical enum tag, textual name, Mach-O CPU type, CPU subtype, and bitness. Dependencies: consumers must define `ARCHINFO`; constants refer to `MachO::CPU_TYPE_*` and `CPU_SUBTYPE_*`. Integration role: single source of truth for enum generation and mapping helpers in adjacent TextAPI code. Risks/study notes: comments claim sorted order by type/subtype, so lookup code may rely on that convention; header uses two-part names like `armv8m.main` as user-facing spellings.
