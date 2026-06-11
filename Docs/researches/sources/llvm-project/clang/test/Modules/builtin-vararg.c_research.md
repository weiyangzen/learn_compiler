# Research: sources/llvm-project/clang/test/Modules/builtin-vararg.c

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/builtin-vararg.c`
Purpose: regression for builtin vararg types during module/PCH deserialization ordering. Key pieces: custom `stdarg.h`, overloaded `implementation_of_builtin`, macro `acos`, PCH + explicit PCM. Role: ensures `__builtin_va_list` is available when preloaded decls need mangling during `InitializeSema`. Risk: deliberately constructed fragile load order.
