# Research: sources/llvm-project/clang/test/AST/ast-dump-lambda-body-not-duplicated.cpp

Source group: `group-005017-87b6d30f72cd`
Grouped report: `Docs/researches/groups/group-005017-87b6d30f72cd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-lambda-body-not-duplicated.cpp`
- Purpose: regression test that a `LambdaExpr` and its synthesized `operator()` share the same body `Stmt*` instead of duplicating it in the AST dump.
- Important symbols/configuration: `Test0` and `Test1` use ordinary and generic lambdas; `FileCheck` captures the `CompoundStmt` pointer from `operator()` and verifies the same address appears again under `LambdaExpr`.
- Integration/risk/study notes: subtle but important for AST memory/model consistency and dump readability. Main risk is lambda dumping accidentally cloning or reprinting distinct body nodes.
