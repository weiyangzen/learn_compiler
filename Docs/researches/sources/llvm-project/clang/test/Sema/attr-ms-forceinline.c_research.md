# Research: sources/llvm-project/clang/test/Sema/attr-ms-forceinline.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-ms-forceinline.c`
Purpose: verifies MSVC-style `[[msvc::forceinline]]` and `[[msvc::forceinline_calls]]` handling in C under both `-fms-extensions` and non-MS mode. Key cases are function-vs-statement placement, ignored-attribute diagnostics, and zero-argument enforcement; integration-wise this is a dialect gate test, and the study note is that statement attributes intentionally redirect users toward the sibling attribute instead of silently accepting misuse.
