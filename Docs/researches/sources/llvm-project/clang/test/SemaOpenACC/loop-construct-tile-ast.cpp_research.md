# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-tile-ast.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-tile-ast.cpp`
AST-dump coverage for `loop tile(...)` clause lowering, including constant expressions, user-defined conversions, dependent expressions, NTTPs, and the `*` wildcard (`OpenACCAsteriskSizeExpr`). `NormalUses` verifies a four-deep loop nest with `tile(S{}, 1, 2, *)`, while `TemplUses<T, Value>` adds `T{}`, `T{} + S{}`, `Value`, and `Value + 3`; the instantiated path confirms constant folding and NTTP substitution. Integration role: protect how tile-size expressions are preserved in the AST and how clause arity maps onto loop-nest depth; risk is highest around dependent arithmetic and user-defined conversion nodes.
