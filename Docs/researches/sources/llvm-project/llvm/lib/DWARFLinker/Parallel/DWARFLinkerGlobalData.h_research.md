# Research: sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DWARFLinkerGlobalData.h

Source group: `group-006319-17e02dbe46ce`
Grouped report: `Docs/researches/groups/group-006319-17e02dbe46ce_research.md`

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/DWARFLinkerGlobalData.h`
- Purpose: shared process-wide services and options container for the parallel linker.
- Important symbols/configuration: `DWARFLinkerOptions` stores target DWARF version, threading, ODR/update modes, accelerator-table selections, Swift interface and object-prefix maps, and verification hooks; `LinkingGlobalData` exposes per-thread allocator, string pool, handlers, and optional target triple.
- Dependencies: `TypePool.h`, public `DWARFLinker` API types, `StringPool`, and `PerThreadBumpPtrAllocator`.
- Integration role: centralizes shared allocators, strings, options, and diagnostics used by all `DwarfUnit`/`LinkContext` instances.
- Risks/study notes: several options are documented as asynchronously accessed; callers must set configuration before link-time parallel work starts.
