# Research: sources/llvm-project/clang/test/CodeGen/catch-nullptr-and-nonzero-offset-ignorelist.c

Source group: `group-005762-612fe9456360`
Grouped report: `Docs/researches/groups/group-005762-612fe9456360_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-nullptr-and-nonzero-offset-ignorelist.c`
- Purpose: pointer-overflow suppression test for null/nonzero-offset instrumentation, in both C and C++ modes.
- Important symbols/configuration: `baseline` must call `__ubsan_handle_pointer_overflow`; `ignorelist_0` uses `no_sanitize("undefined")`; `ignorelist_1` uses `no_sanitize("pointer-overflow")`; `ignore_non_default_address_space` uses `address_space(1)`.
- Dependencies/integration: checks frontend sanitizer gating for pointer arithmetic and the special-case exclusion of non-default address-space pointers.
- Risks/study notes: `no_sanitize("undefined")` suppressing this test shows pointer-overflow is treated as part of that broader family here. The address-space case is easy to miss and matters for targets with nonstandard pointer representations.
