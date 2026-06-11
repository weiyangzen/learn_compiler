# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/LambdaDefaultCapture.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/LambdaDefaultCapture.cpp`
Purpose: checks source location exposure for lambda capture-defaults. Key symbols: `LambdaDefaultCaptureVisitor` and `LambdaExpr::getCaptureDefaultLoc()`. Deps: `TestVisitor.h`. Role: ensures `[=]`/`[&]` introducer metadata is traversable. Risks/study notes: only non-`LCD_None` paths are checked.
