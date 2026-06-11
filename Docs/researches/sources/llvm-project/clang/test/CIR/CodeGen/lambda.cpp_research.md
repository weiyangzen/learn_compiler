# Research: sources/llvm-project/clang/test/CIR/CodeGen/lambda.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/lambda.cpp`
- Purpose: broad coverage for lambda lowering: globals, locals, reference captures, returned closures, `[*this]` vs `[this]`, and invocation of returned closures.
- Important symbols/configuration: `global_lambda`, `fn`, `l0`, `g`, `g2`, `f`, `struct A`; CIR checks closure globals, closure field layout, `cir.copy` for `[*this]`, and pointer capture for `[this]`.
- Dependencies/integration: exercises closure object ABI, name mangling, memcpy-based copy capture, and return-value handling for closure objects versus OGCG’s pointer-coercion behavior in `g`/`g2`.
- Risks/study notes: the visible divergence is that CIR/LLVM return the closure aggregate for `g`/`g2`, while OGCG returns the captured pointer field; that makes this file useful for tracking ABI normalization work.
