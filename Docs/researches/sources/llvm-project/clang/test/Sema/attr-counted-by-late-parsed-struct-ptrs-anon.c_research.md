# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-late-parsed-struct-ptrs-anon.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-late-parsed-struct-ptrs-anon.c`
Purpose: exercises late-parsed `counted_by` lookup through anonymous/named nested structs. Important symbols are `on_pointer_anon_buf`, `on_pointer_nested_anon`, and the rejecting `on_pointer_named_inner`; it also probes currently unsupported non-simple expressions via `sizeof`/`offsetof`. Integration role: validates `GetEnclosingNamedOrTopAnonRecord`-style scope walking once the record is already complete. Risks/study notes: TODOs show expression support is intentionally incomplete even with late parsing.
