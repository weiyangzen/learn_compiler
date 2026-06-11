# Research: sources/llvm-project/clang/unittests/Analysis/CloneDetectionTest.cpp

Source group: `group-006111-cf8e8d12bd4b`
Grouped report: `Docs/researches/groups/group-006111-cf8e8d12bd4b_research.md`

## `sources/llvm-project/clang/unittests/Analysis/CloneDetectionTest.cpp`
- Purpose: verifies clone-detection grouping and constraint-based filtering over function bodies.
- Important symbols: `CloneDetectionVisitor` feeds each `FunctionDecl` body to `CloneDetector::analyzeCodeBody`; `NoBarFunctionConstraint` uses `CloneConstraint::splitCloneGroups` to exclude clones inside functions whose names start with `"bar"`.
- Dependencies: `clang/Analysis/CloneDetection.h`, `DynamicRecursiveASTVisitor`, `clang::tooling::buildASTFromCode`, gtest.
- Integration role: demonstrates how clone detection is populated and post-filtered by constraint combinators.
- Risks: uses tiny synthetic examples, so it validates grouping/filter plumbing more than clone-quality heuristics; no explicit AST build error checks.
- Study notes: good starting point for the clone detector’s constraint pipeline and custom filtering API.
