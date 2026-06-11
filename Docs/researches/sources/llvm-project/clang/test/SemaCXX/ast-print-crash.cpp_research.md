# Research: sources/llvm-project/clang/test/SemaCXX/ast-print-crash.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ast-print-crash.cpp`
Purpose: regression test that `-ast-print` does not crash on malformed input. The intentionally missing semicolon after an anonymous struct definition is the whole subject, and FileCheck only asks that the partial AST prints sanely. Integration role is printer robustness under parse errors.
