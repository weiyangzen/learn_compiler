# Research: sources/llvm-project/clang/test/SemaTemplate/concepts-lambda.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/concepts-lambda.cpp`
Large concepts+lambda interaction suite. It checks constrained generic lambdas in variable templates, concept satisfaction through lambda calls, nested lambdas inside requires-expressions, defaulted template parameters on lambdas, capture packs in constrained lambdas, and many reduced GitHub regressions (`GH60642`, `GH73418`, `GH147772`, `GH193944`, etc.). Integration-wise this is a modern-language stress test for lambda templates as constraint machinery; the main risk is bad substitution depth/context handling or crashes in nested requires/lambda compositions.
