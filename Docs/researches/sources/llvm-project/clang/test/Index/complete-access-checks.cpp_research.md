# Research: sources/llvm-project/clang/test/Index/complete-access-checks.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-access-checks.cpp`
Purpose: broad access-control completion test for members, base classes, `using` declarations, private/protected inheritance, and implicit vs explicit member access. Integration/risk: it exercises libclang’s accessibility labeling in completion results, so regressions usually show up as wrong visibility, missing inherited members, or bad treatment of `using P::member` and private-base exposure.
