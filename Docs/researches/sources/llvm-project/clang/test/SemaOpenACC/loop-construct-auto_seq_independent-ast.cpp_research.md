# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-auto_seq_independent-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-auto_seq_independent-ast.cpp`
- Purpose: AST regression for loop scheduling/independence clauses `auto`, `seq`, and `independent`.
- Key symbols/config: `NormalUses` and templated `TemplUses` each emit one loop per clause kind. FileCheck verifies each clause appears on `OpenACCLoopConstruct` before the expected `ForStmt`, including the degenerate `for(;;)` case under `seq`.
- Integration/risk/study notes: This is a clause-shape test, not a legality matrix. It confirms these three loop clauses are first-class AST nodes and survive template instantiation unchanged.
