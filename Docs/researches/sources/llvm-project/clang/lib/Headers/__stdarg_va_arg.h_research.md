# Research: sources/llvm-project/clang/lib/Headers/__stdarg_va_arg.h

Source group: `group-004922-04012e84cbe1`
Grouped report: `Docs/researches/groups/group-004922-04012e84cbe1_research.md`

## `sources/llvm-project/clang/lib/Headers/__stdarg_va_arg.h`
- Purpose: defines `va_start`, `va_end`, and `va_arg`, with special handling for C23’s changed `va_start` form.
- Important symbols/config: `va_start(...)` maps to `__builtin_c23_va_start` for `__STDC_VERSION__ >= 202311L`, otherwise to classic `__builtin_va_start(ap, param)`; `va_end` and `va_arg` map to builtins.
- Dependencies/integration: central macro layer for `<stdarg.h>` across language revisions.
- Risks/study notes: C23 conditional is the key compatibility detail; this file deliberately does not define `va_copy`, which is split into separate fragments.
