# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-14.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-14.c`
- Purpose: positive test that `va_arg` on a vector type exposes the vector ABI.
- Important symbols/config: includes `<stdarg.h>`; `bar(va_list vl)` returns `va_arg(vl, vector int)[0]`; exported `foo(va_list)` forwards to `bar`.
- Dependencies/integration: requires analysis of varargs access sites, not just declarations/calls.
- Risks/study notes: another conservative ABI-leak case; using vector `va_arg` reveals dependence on vector varargs layout.
