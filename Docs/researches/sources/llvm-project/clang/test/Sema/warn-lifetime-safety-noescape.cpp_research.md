# Research: sources/llvm-project/clang/test/Sema/warn-lifetime-safety-noescape.cpp

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-noescape.cpp`
- Purpose: verifies `[[clang::noescape]]` enforcement by warning whenever a noescape parameter is returned, stored, or otherwise escapes.
- Important symbols/config: includes `Inputs/lifetime-analysis.h`; core types `MyObj` and `View`; scenarios cover direct returns, locals, globals, static fields, thread_local, member fields, mixed `noescape`+`lifetimebound`, pointer/ref conversions, lifetimebound/unannotated callees, and lambda capture into `std::function`.
- Dependencies/integration: annotation-aware escape analysis across direct returns and storage writes.
- Risks/study notes: comments record undetected escapes through other parameters and unclear behavior when both `noescape` and `lifetimebound` are present; this file defines current intended enforcement surface for `noescape`.
