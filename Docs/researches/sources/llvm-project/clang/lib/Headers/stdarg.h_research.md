# Research: sources/llvm-project/clang/lib/Headers/stdarg.h

Source group: `group-004941-b544f7ca3391`
Grouped report: `Docs/researches/groups/group-004941-b544f7ca3391_research.md`

## `sources/llvm-project/clang/lib/Headers/stdarg.h`
Implements a re-entrant, subset-selectable `<stdarg.h>` using `__need_*` feature macros and helper headers such as `__stdarg_va_list.h` and `__stdarg_va_arg.h`. It has an MVS special path using `include_next`, otherwise defaults to exposing `__gnuc_va_list`, `va_list`, `va_arg`, `__va_copy`, and `va_copy` when no subset was requested; integration role is textual-header support for libc/POSIX headers and Clang modules. Risks/study notes: include order and `__need_*` state matter, `va_copy` availability tracks language mode/ANSI strictness, and actual ABI details live in the subheaders, not here.
