# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/ProgramStateTrait.h

Source group: `group-004816-ec8260c3fce2`
Grouped report: `Docs/researches/groups/group-004816-ec8260c3fce2_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/ProgramStateTrait.h`
Purpose: supplies the trait/macro machinery used by `ProgramState`’s generic data map. Important symbols/configuration: `REGISTER_TRAIT_WITH_PROGRAMSTATE`, collection registration macros, and `ProgramStatePartialTrait` specializations for `ImmutableMap`, `ImmutableSet`, `ImmutableList`, integral, enum, and pointer payloads. Dependencies: LLVM immutable containers and bump allocator; no analyzer runtime logic here beyond type adaptation to `void *`. Integration role: lets checker and core code define persistent per-state data with factory-managed contexts and standardized `set/get/add/remove/contains` operations. Risks: traits registered in anonymous namespaces are intentionally TU-local; pointer/integer-like traits are raw `uintptr_t` casts, so lifetime and aliasing are caller responsibilities; macro use outside intended scope can create duplicate or inaccessible GDM keys. Study notes: the important concept is “GDM key = static address from `GDMIndex()`; payload = immutable structure root or trivially cast scalar”.
