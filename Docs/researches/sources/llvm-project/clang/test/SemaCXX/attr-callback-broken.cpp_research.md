# Research: sources/llvm-project/clang/test/SemaCXX/attr-callback-broken.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-callback-broken.cpp`
Purpose: negative tests for `callback` attribute with C++23 explicit object parameters. `ExplicitParameterObject` shows that using `0`/`this` as a callback payload reference is invalid because there is no implicit `this`. Integration role is callback attribute indexing/name resolution with explicit object syntax.
