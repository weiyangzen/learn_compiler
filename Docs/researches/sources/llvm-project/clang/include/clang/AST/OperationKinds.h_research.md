# Research: sources/llvm-project/clang/include/clang/AST/OperationKinds.h

Source group: `group-004773-942805d85e8c`
Grouped report: `Docs/researches/groups/group-004773-942805d85e8c_research.md`

## `sources/llvm-project/clang/include/clang/AST/OperationKinds.h`
Public enum definitions generated from `OperationKinds.def`: `CastKind`, `BinaryOperatorKind`, `UnaryOperatorKind`, plus `ObjCBridgeCastKind`. Dependency is intentionally narrow: this header includes the `.def` file and exposes stable enum names like `CK_*`, `BO_*`, `UO_*`. Its role is to give AST nodes and downstream consumers a shared operation taxonomy. Study note: behavior is mostly defined elsewhere; this file is the enum-materialization layer.
