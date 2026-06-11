# Research: sources/llvm-project/clang/test/Parser/cxx-ambig-paren-expr-asan.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-ambig-paren-expr-asan.cpp`
- Purpose: regression for a former use-after-free in `ParseCXXAmbiguousParenExpression` on malformed `int H((int()[)]);`.
- Key items: ASan-oriented syntax-only test with bracket/expr mismatch diagnostics.
- Role / risks / notes: protects parser token-buffer lifetime during ambiguous parenthesized-expression recovery; minimal semantic content, high crash-repro value.
