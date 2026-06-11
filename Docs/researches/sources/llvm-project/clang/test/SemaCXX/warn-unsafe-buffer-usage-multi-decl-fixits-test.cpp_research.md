# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-fixits-test.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-fixits-test.cpp`
Parseable-fixit/FileCheck test for multi-declaration pointer groups that should or should not be rewritten to `std::span<int>`. Functions `foo1a`..`foo3b` model assignment graphs where bounds can propagate or where `.data()`-based rewrites are intentionally withheld. Risk/study point: several `FIXME` comments mark cases the analyzer can diagnose but not safely autofix.
