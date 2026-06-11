# Research: sources/llvm-project/clang/test/Headers/stddef.c

Source group: `group-005826-46b55f8ebd64`
Grouped report: `Docs/researches/groups/group-005826-46b55f8ebd64_research.md`

## `sources/llvm-project/clang/test/Headers/stddef.c`
Purpose: comprehensive availability/diagnostic test for `<stddef.h>`. Important symbols/config: probes `ptrdiff_t`, `size_t`, `rsize_t`, `wchar_t`, `NULL`, `nullptr_t`, `unreachable`, `max_align_t`, `offsetof`, and `wint_t` before include, after normal include, and after opting into `rsize_t` via `__STDC_WANT_LIB_EXT1__`. Dependencies: `<stddef.h>` and module-mode diagnostic verifier. Integration role: documents which names are standard, optional, or gated, and how modules report hidden declarations. Risks/study: the file intentionally depends on first-use diagnostic behavior for “known but not visible” types.
