# Research: sources/llvm-project/clang/test/CIR/CodeGen/function-to-pointer-decay.c

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/function-to-pointer-decay.c`
- Purpose: verifies function-to-pointer decay, casts between function pointer types, and indirect/direct call lowering.
- Important symbols: `f`, `f1`, `f2`, `test_lvalue_cast`. `f1` checks unused cast decay; `f2` checks dereference-and-call; `test_lvalue_cast` checks typed bitcast then call with `42`.
- Dependencies/integration: uses CIR function pointer types `!cir.ptr<!cir.func<...>>` and `cir.cast`, then compares against LLVM direct call behavior.
- Risks/study notes: the casted call is intentionally ABI-sketchy in source terms, so the test is about preserving Clang’s accepted semantics, not language safety.
