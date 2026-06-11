# Research: sources/llvm-project/clang/unittests/Sema/SemaNoloadLookupTest.cpp

Source group: `group-006127-8ae6a91d0c22`
Grouped report: `Docs/researches/groups/group-006127-8ae6a91d0c22_research.md`

## `sources/llvm-project/clang/unittests/Sema/SemaNoloadLookupTest.cpp`
- Purpose: ensures `LookupVisibleDecls(..., LoadExternal=false)` on imported modules does not trigger unwanted external loading while still returning visible declarations.
- Important symbols: temp-directory fixture, `GenerateModuleInterface`, `TrivialVisibleDeclConsumer`, `NoloadLookupConsumer`, and `GenerateReducedModuleInterfaceAction`.
- Dependencies/integration: builds C++20 module BMIs on disk, imports them, then inspects `std` namespace visible decls through Sema.
- Risks/study notes: the assertion `FoundNum == 1` is a compact proxy for “visible but noload”; this is sensitive to module contents and lookup semantics, not ordinary name lookup.
