# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-error2.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-error2.c`
Purpose: Feature-gating diagnostic test for SystemZ builtins requiring transactional execution or vector support. Important symbol is `f0`, whose body intentionally triggers errors for `__builtin_tbegin` and `__builtin_s390_vaq`. Integration role is enforcement of target-feature requirements in sema/codegen entrypoints. Risk/study note: useful for understanding which builtins are not universally available even on the same triple.
