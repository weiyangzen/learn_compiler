# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFContext.h

Source group: `group-006185-d586c86324da`
Grouped report: `Docs/researches/groups/group-006185-d586c86324da_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFContext.h`
- Purpose: top-level DWARF facade over a `DWARFObject`, exposing unit discovery, DIE/line/local lookup, section dumping, verification, DWO/DWP handling, and `DIContext` APIs used by symbolization/debug consumers.
- Important symbols/config: `DWARFContextState` abstracts all lazily parsed/thread-sensitive caches; `MaxVersion`, `ParseCUTUIndexManually`, `RecoverableErrorHandler`/`WarningHandler`, `ProcessDebugRelocations`, and the `create(...)` factories control parsing mode, error policy, and object/section-backed construction.
- Dependencies/integration/risk: depends on `DWARFUnitVector`, abbrev/line/frame/macro/aranges/index types, and `object::ObjectFile`; the state indirection is central to thread-safe lazy parsing, but also a study hotspot because many APIs implicitly trigger parsing and lifetime/caching behavior is not visible in this header.
