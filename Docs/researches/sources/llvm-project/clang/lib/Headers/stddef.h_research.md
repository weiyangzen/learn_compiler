# Research: sources/llvm-project/clang/lib/Headers/stddef.h

Source group: `group-004941-b544f7ca3391`
Grouped report: `Docs/researches/groups/group-004941-b544f7ca3391_research.md`

## `sources/llvm-project/clang/lib/Headers/stddef.h`
Like `stdarg.h`, this is a multi-include textual header driven by `__need_*` macros to selectively expose pieces of `<stddef.h>`. Important configuration includes first-include/module-sensitive `NULL` handling, C23/C++ gates for `nullptr_t` and `unreachable`, optional `rsize_t`, and helper subheaders such as `__stddef_size_t.h`, `__stddef_null.h`, and `__stddef_offsetof.h`; integration role is compatibility glue for libc headers and Clang modules. Risks/study notes: module leakage and first-include behavior are explicitly managed, `wint_t` is intentionally opt-in, and consumers must not assume a monolithic one-shot header.
