# Research: sources/llvm-project/clang/test/AST/multistep-explicit-cast-json.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/multistep-explicit-cast-json.cpp`
JSON AST regression for multi-step integral casts in C++. It drives `%clang_cc1 -fsyntax-only -ast-dump=json` and checks `ImplicitCastExpr`, `CStyleCastExpr`, `CXXStaticCastExpr`, and `CXXFunctionalCastExpr`, including alias-preserving `qualType`/`desugaredQualType`, `castKind`, source ranges, and `isPartOfExplicitCast`; the main risk is brittle FileCheck coupling to JSON shape and token offsets, but it is a precise map of how explicit casts wrap inner implicit conversions.
