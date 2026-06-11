# Research: sources/llvm-project/clang/test/DebugInfo/CXX/gline-tables-only-codeview.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/gline-tables-only-codeview.cpp`
Purpose: verifies that even in `line-tables-only` CodeView mode, some scoped function/type records are still emitted when needed for function-scope entities such as methods and lambdas. Key symbols are `NS::C`, `lambda1`, `lambda2`, `lambda_params`, and `test`. Integration role: low-info Windows debug usability.
