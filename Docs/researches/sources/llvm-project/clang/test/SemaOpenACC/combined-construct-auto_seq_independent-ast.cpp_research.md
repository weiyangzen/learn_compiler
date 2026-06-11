# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-auto_seq_independent-ast.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-auto_seq_independent-ast.cpp`
Purpose: AST dump test for mutually-related loop scheduling clauses `auto`, `seq`, and `independent` on combined constructs. Both normal and templated functions confirm each clause appears on the `OpenACCCombinedConstruct` node and that instantiations preserve the same structure. Integration role: AST-side companion to the large semantic legality matrix. Risk/study note: low semantic complexity; mostly verifies clause attachment and loop body shape.
