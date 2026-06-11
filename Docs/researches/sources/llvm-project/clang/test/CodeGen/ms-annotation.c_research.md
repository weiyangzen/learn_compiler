# Research: sources/llvm-project/clang/test/CodeGen/ms-annotation.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-annotation.c`
Purpose: checks `__annotation` lowering to `llvm.codeview.annotation` metadata calls. `test1` covers 1-3 strings, concatenated wide strings, and unicode escaping; tests run with two wchar models and with `-O2` to ensure optimization preserves the intrinsics. Integration role is MS debug/annotation support; risk is string encoding or metadata folding bugs.
