# Research: sources/llvm-project/clang/test/Index/complete-cached-globals.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-cached-globals.cpp`
Purpose: regression for cached-global completion so namespace-imported names `SomeClass` and `SomeFunction` appear unqualified. Risk/study: it compares normal and editing+caching flows and specifically guards against leaking `SomeNamespace::` qualification into cached completion results.
