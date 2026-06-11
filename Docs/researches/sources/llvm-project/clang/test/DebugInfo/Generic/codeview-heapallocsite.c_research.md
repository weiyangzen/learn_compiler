# Research: sources/llvm-project/clang/test/DebugInfo/Generic/codeview-heapallocsite.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/codeview-heapallocsite.c`
Purpose: checks `!heapallocsite` metadata on allocator calls in CodeView mode, including cast-sensitive type selection. Important symbols are `alloc_void`, `alloc_foo`, locals `p/w/q/r`, and the `Foo` vs `Bar` `DICompositeType` attachments. Integration role is `__declspec(allocator)` lowering with heap-allocation-site typing; risk is cast-walk policy changes.
