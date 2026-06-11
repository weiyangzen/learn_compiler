# Research: sources/llvm-project/clang/test/SemaCXX/typo-correction.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/typo-correction.cpp`
- Purpose: broad regression suite for C++ typo-correction in Sema and parser recovery. It verifies both suggestion quality and cases where no suggestion should be produced.
- Important symbols/config: dense namespace-scoped mini-tests (`PR21817`, `cache_invalidation_test`, `PR47272`, etc.) with `// expected-error` / `expected-note` annotations; `-fspell-checking-limit=0` forces correction search, and the file is run in default mode and `-std=c++20`.
- Dependencies/integration: exercises many Clang paths indirectly via syntax forms: name lookup, member lookup, base/member initializers, template arguments, redeclarations, using-decls, casts, `sizeof...`, range-for, enum constants, access control, and namespace qualification.
- Risks/study notes: the main theme is callback-filtered typo correction and cache invalidation. Many cases intentionally distinguish “closest spelling” from “contextually valid correction”, so this file is useful when touching `CorrectTypo`, lookup callbacks, or recovery diagnostics.
