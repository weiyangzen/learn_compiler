# Research: sources/llvm-project/clang/test/AST/ast-dump-APValue-anon-union.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-APValue-anon-union.cpp`
Purpose: validates AST dump serialization of constexpr values involving anonymous unions nested in structs and unions. Important symbols are `S0`, `U0`, `U1`, and `Test()` locals `s0`, `u0a`, `u0b`, `u1a`, `u1b`, covering default member initializers and list-init paths. Integration is APValue pretty-printing for anonymous union field selection; risk is anonymous-field naming stability in dumped paths.
