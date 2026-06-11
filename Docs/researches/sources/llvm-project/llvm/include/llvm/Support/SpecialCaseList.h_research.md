# Research: sources/llvm-project/llvm/include/llvm/Support/SpecialCaseList.h

Source group: `group-006237-26f7f8304494`
Grouped report: `Docs/researches/groups/group-006237-26f7f8304494_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/SpecialCaseList.h`
Purpose: declares the sanitizer “special case list” parser/query API for allowlists, blocklists, and DFSan ABI lists. Important symbols are `SpecialCaseList`, nested `Section`, factory methods `create/createOrDie`, query methods `inSection` and `inSectionBlame`, and protected `createInternal/parse/addSection` for subclass reuse. Dependencies include `BumpPtrAllocator`, `Expected/Error`, `MemoryBuffer`, `StringRef`, and `vfs::FileSystem`; storage is owned by `StrAlloc` and `Sections`. Integration role: shared support layer for sanitizer tooling that needs stable parsing plus “blame” file/line reporting. Risks/study notes: semantics depend on glob matching and section-prefix-category interpretation implemented elsewhere; `NotFound = {0,0}` and 1-based line numbers matter for callers; class is non-copyable and uses pimpl (`SectionImpl`) for ABI stability.
