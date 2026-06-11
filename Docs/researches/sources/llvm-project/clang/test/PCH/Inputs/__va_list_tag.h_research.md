# Research: sources/llvm-project/clang/test/PCH/Inputs/__va_list_tag.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/__va_list_tag.h`
Purpose: alternate `va_list` fixture that bypasses libc by defining `typedef __builtin_va_list va_list;`. Important symbols are that typedef and `extern int myvfprintf(const char *, va_list);`. Dependencies/integration: used by a FreeBSD-target PCH regression for `__builtin_va_list` identity. Risk/study note: ABI-sensitive because builtin `va_list` representation is target dependent.
