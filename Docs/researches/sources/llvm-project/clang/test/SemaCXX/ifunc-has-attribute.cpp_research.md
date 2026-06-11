# Research: sources/llvm-project/clang/test/SemaCXX/ifunc-has-attribute.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ifunc-has-attribute.cpp`
Purpose: tests `__has_attribute(ifunc)` platform availability. Symbols/config: compile-time `#if __has_attribute(ifunc)` with `SUPPORTED` / `NOT_SUPPORTED` macros selected per RUN line. Dependencies/integration: build-configuration test, not a language semantic test. Risks/study: guards against silent platform support drift.
