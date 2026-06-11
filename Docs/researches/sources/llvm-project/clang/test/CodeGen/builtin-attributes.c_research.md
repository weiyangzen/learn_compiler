# Research: sources/llvm-project/clang/test/CodeGen/builtin-attributes.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-attributes.c`
Purpose: checks builtin library calls inherit appropriate IR attributes and control-flow semantics. `f0` ensures varargs declaration shape for `printf`, `f1` expects `exit` to be followed by `unreachable`, `f2` checks `__builtin_strstr` is `nounwind`, and `f3` verifies `frexp`, `modf`, and `remquo` variants are not marked `readnone` because they write through pointer arguments. Integration role: maintains correct call attributes for builtin and libc-bound calls. Risk/study note: the asm labels on `modf*` intentionally disable intrinsic folding so call attributes stay visible.
