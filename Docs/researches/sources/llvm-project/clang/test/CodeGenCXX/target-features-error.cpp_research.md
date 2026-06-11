# Research: sources/llvm-project/clang/test/CodeGenCXX/target-features-error.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/target-features-error.cpp`
Semantic/codegen diagnostic test ensuring `always_inline` functions/operators/ctors/dtors with `target("avx512f")` are rejected when called from contexts lacking that feature, including lambda bodies. The `TEST1`-`TEST4` partitions make the context changes explicit. The risk is feature-set leakage across lexical nesting or missed destructor diagnostics during cleanup generation.
