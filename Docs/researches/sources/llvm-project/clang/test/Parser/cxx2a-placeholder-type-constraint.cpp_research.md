# Research: sources/llvm-project/clang/test/Parser/cxx2a-placeholder-type-constraint.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx2a-placeholder-type-constraint.cpp`
- Purpose: placeholder-type-constraint parsing for constrained `auto` / `decltype(auto)` and bad concept kinds/arity.
- Key items: concepts `C`, `ns::D`; variable/function examples `foo`, `foo1`..`foo4`; namespaces `non_type`, `arity`.
- Role / risks / notes: key file for “expected `auto` or `decltype(auto)` after concept name” diagnostics.
