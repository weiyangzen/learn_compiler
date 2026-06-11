# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-ast.cpp`
- Purpose: AST regression for base `loop` construct formation, association with `for`/range-for`, and parent compute-construct tracking.
- Key symbols/config: `NormalFunc` and templated `TemplFunc<T>` cover orphan loops, `_Pragma("acc loop")`, range-for loops, dependent loop variable types, and loops nested under `parallel`/`serial`. FileCheck asserts `OpenACCLoopConstruct` with `<orphan>` or `parent: parallel`, along with full `ForStmt`/`CXXForRangeStmt` structure.
- Integration/risk/study notes: This is the baseline AST file for loop constructs. The parent-tracking checks are particularly important because later clause legality depends on whether a loop is orphaned or associated with a compute construct.
