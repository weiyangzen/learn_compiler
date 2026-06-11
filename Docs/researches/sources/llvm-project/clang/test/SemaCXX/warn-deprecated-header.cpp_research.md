# Research: sources/llvm-project/clang/test/SemaCXX/warn-deprecated-header.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-deprecated-header.cpp`
Purpose: verifies deprecated-header behavior via `__DEPRECATED` and `#warning`, and that `-Werror` still accepts the file in the second run configuration. Symbols are just the preprocessor guard. Integration role: driver/preprocessor warning plumbing. Study note: this is header-policy infrastructure, not language semantics.
