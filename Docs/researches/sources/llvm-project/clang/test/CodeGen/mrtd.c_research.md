# Research: sources/llvm-project/clang/test/CodeGen/mrtd.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/mrtd.c`
Purpose: tests `-mrtd` calling convention selection on i386 and m68k. `foo`/`baz` should use `x86_stdcallcc` or `m68k_rtdcc`, while variadic `qux` must remain plain C calling convention and `quux` must call it normally. Integration role is target-specific CC lowering; risk is applying callee-pop conventions to variadics or the wrong target.
