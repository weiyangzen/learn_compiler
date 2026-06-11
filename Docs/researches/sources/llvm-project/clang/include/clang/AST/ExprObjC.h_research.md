# Research: sources/llvm-project/clang/include/clang/AST/ExprObjC.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/ExprObjC.h`
- Purpose: declares Objective-C-specific `Expr` AST nodes, covering literals (`@"..."`, `@42`, `@[]`, `@{}`), selector/protocol/encode expressions, ivar/property/subscript references, message sends, ARC helper expressions, bridging casts, and availability checks.
- Important symbols: `ObjCObjectLiteral` centralizes constant-initializer/global-allocation state; `ObjCArrayLiteral`, `ObjCDictionaryLiteral`, and `ObjCMessageExpr` use `llvm::TrailingObjects` for compact variable-sized storage; `ObjCPropertyRefExpr` packs explicit-vs-implicit property resolution and getter/setter messaging flags into `PointerIntPair`; `ObjCMessageExpr` encodes receiver kind, selector/method, selector-location strategy, and argument array in one node.
- Dependencies/configuration: tightly coupled to `Expr`, `DeclObjC`, `SelectorLocationsKind`, `ComputeDependence`, `SourceLocation`, `VersionTuple`, and LLVM pointer/tag utilities. Many constructors call `computeDependence(this)`, so template/instantiation state is part of node formation, not a later pass.
- Integration role: this is the AST surface that Sema, serialization, AST dumping, ARC analysis, and CodeGen consume for Objective-C semantics. Friend declarations to `ASTStmtReader`/`Writer` show these nodes are serialized/deserialized directly and must preserve exact layout conventions.
- Risks: multiple nodes rely on `reinterpret_cast`-based child iteration and fixed trailing layout assumptions; `ObjCDictionaryLiteral::children()` even `static_assert`s `KeyValuePair` size. `ObjCPropertyRefExpr` and `ObjCMessageExpr` multiplex different receiver/storage modes into tagged pointers, so misuse can silently corrupt interpretation.
- Study notes: trace receiver modeling differences across `ObjCPropertyRefExpr`, `ObjCSubscriptRefExpr`, and `ObjCMessageExpr`; those abstractions explain how dot syntax, subscripting, and message sends lower into pseudo-objects and method dispatch.
