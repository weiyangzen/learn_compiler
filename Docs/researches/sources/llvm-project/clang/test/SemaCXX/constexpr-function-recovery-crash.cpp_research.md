# Research: sources/llvm-project/clang/test/SemaCXX/constexpr-function-recovery-crash.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constexpr-function-recovery-crash.cpp`
Purpose: stress-tests recovery from broken constexpr bodies containing undeclared identifiers, malformed loops/switches, invalid returns, infinite loops, and dependent errors. Key symbols are `test1`-`test12` plus the `TEST_EVALUATE` macro family that probes many bad control-flow forms. Integration role is crash resistance during constant evaluation and recovery AST handling; risk is bogus follow-on diagnostics or evaluator hangs.
