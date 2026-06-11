# Research: sources/llvm-project/clang/test/SemaCXX/vartemplate-lambda.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/vartemplate-lambda.cpp`
- Purpose: tests variable-template initialization and instantiation when the initializer is a lambda or immediate lambda call.
- Important symbols/config: `fn0`, `fn1`, `v1`, `S::t`, `v2`; failures arise from default lambda arguments instantiated with bad `T`, non-constant `constexpr` init, and dependent `foo3<C>()`.
- Dependencies/integration: variable template instantiation timing, lambda closure `operator()` instantiation, default argument substitution, and constexpr evaluation.
- Risks/study notes: useful for debugging “when does this lambda body/default arg instantiate?” questions in variable templates.
