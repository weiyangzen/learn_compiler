# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-lambda-explicit-template-params.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-lambda-explicit-template-params.cpp`
- Purpose: tests mangling of lambdas with explicit template parameter lists, including template-template params, packs, collisions, and pack expansions.
- Important symbols/config: `inline_func`, inline variable `pack`, `collision`, `expanded`, namespace `pack_not_pack_expansion`, template `f`.
- Dependencies/integration: Itanium ABI, C++2a.
- Risks/study notes: concentrated lambda-mangling reference for modern templated lambdas; comments note a few open questions/FIXMEs.
