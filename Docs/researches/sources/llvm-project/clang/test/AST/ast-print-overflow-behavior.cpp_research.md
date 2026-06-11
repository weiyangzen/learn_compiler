# Research: sources/llvm-project/clang/test/AST/ast-print-overflow-behavior.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-overflow-behavior.cpp`
Regression for printing experimental overflow-behavior type attributes with `-fexperimental-overflow-behavior-types`. It checks that GNU spelling and shorthand spell as `__ob_trap` / `__ob_wrap` in AST output and survive round-tripping through printed source; integration role is attribute canonicalization, and the explicit diff run makes this sensitive to any printer instability.
