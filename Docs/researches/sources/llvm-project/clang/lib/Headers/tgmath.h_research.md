# Research: sources/llvm-project/clang/lib/Headers/tgmath.h

Source group: `group-004941-b544f7ca3391`
Grouped report: `Docs/researches/groups/group-004941-b544f7ca3391_research.md`

## `sources/llvm-project/clang/lib/Headers/tgmath.h`
Implements C99 type-generic math by overloading static inline wrappers and macro redirection, after including `<math.h>` and, for C, `<complex.h>`. Key machinery is `__tg_promote` plus `__tg_promote1/2/3`, `_TG_ATTRS` overloadable wrappers, and a long sequence of `#undef`/`#define` remappings for real/complex math APIs; integration role is emulating `_Generic`-like dispatch using Clang overloading in C mode. Risks/study notes: this header intentionally rewrites many standard names as macros, depends on Clang `__overloadable__`, leaves C++ to `<math.h>`, and subtle promotion/complex-selection behavior is the main area to study.
