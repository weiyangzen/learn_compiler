# Research: sources/llvm-project/clang/lib/AST/NSAPI.cpp

Source group: `group-004834-c0c51d0b7b18`
Grouped report: `Docs/researches/groups/group-004834-c0c51d0b7b18_research.md`

## `sources/llvm-project/clang/lib/AST/NSAPI.cpp`
Purpose: provides a cached AST utility for recognizing and constructing Objective-C Foundation / Cocoa identifiers and selectors used by semantic analysis, literal lowering, and diagnostics.

Important symbols/configuration:
- `NSAPI` stores lazily initialized `IdentifierInfo*` and `Selector` caches tied to one `ASTContext`.
- Selector families are grouped by enum kinds: `NSStringMethodKind`, `NSArrayMethodKind`, `NSDictionaryMethodKind`, `NSSetMethodKind`, `NSNumberLiteralMethodKind`.
- `getNSNumberFactoryMethodKind(QualType)` maps builtin / typedef’d scalar types to the correct `NSNumber` factory or initializer selector kind, with special handling for ObjC typedefs `BOOL`, `NSInteger`, `NSUInteger`.
- ObjC-only helpers include `isObjCBOOLType`, `isObjCNSIntegerType`, `isObjCNSUIntegerType`, `isObjCEnumerator`, `isSubclassOfNSClass`, `GetNSIntegralKind`.

Dependencies:
- Uses `ASTContext` identifier and selector tables as the canonical interning mechanism.
- Depends on ObjC AST nodes (`ObjCInterfaceDecl`, selectors, `DeclRefExpr`, `EnumConstantDecl`) and Clang type nodes (`BuiltinType`, `TypedefType`).
- `llvm::StringSwitch` is used for typedef-name classification in `GetNSIntegralKind`.

Integration role:
- Centralizes hard-coded Foundation knowledge so ObjC semantic checks can ask semantic questions without duplicating selector spelling logic.
- Supports recognition of collection subscripting/mutation selectors, NSString constructors, NSNumber literal construction, and typedef-based integral-family classification.
- Because it interns everything through `ASTContext`, repeated queries are cheap after first use.

Risks:
- Coverage is intentionally enumerated and therefore brittle: newly relevant Foundation APIs or selector spellings require manual extension.
- `isMacroDefined` only checks identifier macro presence and explicitly ignores module visibility nuances.
- `GetNSIntegralKind` relies on typedef spelling, not deeper semantic equivalence; equivalent user typedef chains only match if they preserve the expected names.
- `get*MethodKind(Selector)` performs linear scans over small enum spaces; fine today, but it is table-driven rather than generated.

Study notes:
- Read `getNSClassId`, then the selector constructors, then the reverse lookup helpers (`getNSArrayMethodKind`, etc.).
- The `NSNumber` mapping logic is the densest semantic part; it shows how ObjC typedef recognition layers on top of builtin-type dispatch.
- This file is pure AST/semantic utility: no parsing, no CodeGen, no runtime queries.
