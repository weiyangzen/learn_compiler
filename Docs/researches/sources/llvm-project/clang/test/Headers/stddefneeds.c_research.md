# Research: sources/llvm-project/clang/test/Headers/stddefneeds.c

Source group: `group-005826-46b55f8ebd64`
Grouped report: `Docs/researches/groups/group-005826-46b55f8ebd64_research.md`

## `sources/llvm-project/clang/test/Headers/stddefneeds.c`
Purpose: exhaustive `__need_*` test matrix for `<stddef.h>` in C99/C23 and modules. Important symbols/config: staged includes request `ptrdiff_t`, `size_t`, `rsize_t`, `wchar_t`, `NULL`, `nullptr_t`, `unreachable`, `max_align_t`, `offsetof`, and `wint_t` one at a time, then verify only the requested subset became available. Dependencies: `<stddef.h>` and module cache behavior. Integration role: validates Clang’s split-header implementation used by system headers and modules. Risks/study: test outcome is deliberately order-dependent because earlier probes build module fragments and suppress repeated visibility diagnostics.
