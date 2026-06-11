# Research: sources/llvm-project/clang/test/SemaCXX/warn-static-function-inheader.h

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-static-function-inheader.h`
Purpose: header-only test that a `static` function in a header should be `static inline`. Its role is purely diagnostic-policy coverage for header-declared internal-linkage functions likely to cause duplication across TUs.
