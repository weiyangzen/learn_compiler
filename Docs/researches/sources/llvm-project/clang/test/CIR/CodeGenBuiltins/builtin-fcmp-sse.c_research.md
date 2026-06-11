# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-fcmp-sse.c

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-fcmp-sse.c`
- Purpose: checks lowering of selected SSE compare builtins that return vector mask values encoded as floating-point vectors.
- Important symbols: `__builtin_ia32_cmpnleps/pd` and `cmpnltps/pd`; CIR computes the positive predicate (`le`/`lt`), negates the integer mask with `cir.not`, then bitcasts back to float/double vectors, while OGCG uses directly inverted unordered predicates (`ugt`/`uge`).
- Dependencies/integration/risk/study notes: depends on precise NaN-sensitive predicate equivalence and bit-pattern mask conventions (`all ones` for true); risk is semantic mismatch if negate-after-ordered-compare is not actually equivalent to the intended SSE unordered/not-less forms.
