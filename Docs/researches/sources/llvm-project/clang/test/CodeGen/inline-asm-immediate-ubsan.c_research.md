# Research: sources/llvm-project/clang/test/CodeGen/inline-asm-immediate-ubsan.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/inline-asm-immediate-ubsan.c`
Purpose: ensures inline-asm immediates remain constants even when signed-overflow sanitizer is enabled. Important cases are `"i"` and `"I"` constraints in `test_inlineasm_i`/`test_inlineasm_I`, using `1 + 1` and a `static const int N` expression. Dependency is UBSan-enabled CodeGen; the test specifically rejects lowering the immediate through overflow-check intrinsics. Integration role: keeps constant-expression emission on the asm operand path separate from sanitizer instrumentation. Risk/study note: `"I"` is stricter than `"i"`, so the test validates both symbolic and strict-immediate behavior.
