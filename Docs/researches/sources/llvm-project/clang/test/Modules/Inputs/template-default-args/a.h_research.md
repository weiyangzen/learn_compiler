# Research: sources/llvm-project/clang/test/Modules/Inputs/template-default-args/a.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/template-default-args/a.h`
Purpose: corpus for default template argument merging and deferred lookup. Key symbols: `A`..`L`, `FriendL`, `DeferredLookup::X/f/n/S`, indirect alias templates. Role: input for cross-header default-arg consistency tests. Risks: relies on external `BEGIN`/`END` markers and on deferred template instantiation behavior.
