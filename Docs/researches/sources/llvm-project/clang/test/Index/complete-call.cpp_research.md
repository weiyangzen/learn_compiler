# Research: sources/llvm-project/clang/test/Index/complete-call.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-call.cpp`
Purpose: very large overload-completion matrix for free functions, member functions, templates, defaulted template parameters, variadics, and current-parameter placement across many cursor positions. Integration/risk: this is a core study file for how `c-index-test` formats `OverloadCandidate` signatures and tracks argument position, and it is highly line/column sensitive.
