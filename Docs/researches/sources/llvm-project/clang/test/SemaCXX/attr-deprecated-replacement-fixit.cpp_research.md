# Research: sources/llvm-project/clang/test/SemaCXX/attr-deprecated-replacement-fixit.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-deprecated-replacement-fixit.cpp`
Purpose: checks replacement-based fix-its for deprecated entities, both via plain `deprecated` and `availability(..., replacement=...)`. `f_8`/`new8` and `f_2`/`new2` are the concrete pairs. Integration role is diagnostics UX and automated fix-it correctness.
