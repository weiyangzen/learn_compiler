# Research: sources/llvm-project/clang/test/AST/ast-dump-pragma-unroll.cpp

Source group: `group-005026-d5b56ff3b986`
Grouped report: `Docs/researches/groups/group-005026-d5b56ff3b986_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-pragma-unroll.cpp`
Purpose: regression for value-dependent `#pragma unroll` handling in templates and how it surfaces as loop-hint attributes in the AST.

Important symbols/config:
- Template `value_dependent<Flag>(int n)`, `constexpr int N = 100`, helper lambdas `init`, `cond`, `iter`.
- Two pragmas: `#pragma unroll Flag ? 1 : N` and `#pragma unroll Flag ? 0 : N`.
- Checks look for `LoopHintAttr ... unroll UnrollCount Numeric` and `LoopHintAttr ... unroll Unroll Disable`.

Dependencies/integration role:
- Depends on parsing/evaluating pragma arguments in value-dependent template contexts and attaching loop-hint attrs.
- Covers the semantic distinction between positive unroll counts and `0` meaning disable.

Risks/study notes:
- This test is intentionally compact: it checks attribute kinds, not full loop subtrees.
- The duplicated expected attrs indicate the dump exposes multiple instances of these hints, which is worth keeping in mind when reading template AST output.
