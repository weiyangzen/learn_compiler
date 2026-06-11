# Research: sources/llvm-project/clang/lib/AST/ExprObjC.cpp

Source group: `group-004832-e78fde4d06ff`
Grouped report: `Docs/researches/groups/group-004832-e78fde4d06ff_research.md`

## `sources/llvm-project/clang/lib/AST/ExprObjC.cpp`
- Purpose: implements Objective-C AST expression node behavior for literals, property references, message sends, and bridged casts declared in `ExprObjC.h`.
- Important symbols: `ObjCArrayLiteral::Create/CreateEmpty`, `ObjCDictionaryLiteral::Create/CreateEmpty`, `ObjCPropertyRefExpr::getReceiverType`, `ObjCMessageExpr` constructors plus `alloc`, `initArgsAndSelLocs`, `getCallReturnType`, `getReceiverRange`, `getSelector`, `children`, and `ObjCBridgedCastExpr::getBridgeKindName`.
- Storage/layout details: array and dictionary literals use `ASTContext::Allocate` plus trailing objects; `ObjCDictionaryLiteral` conditionally stores `ExpansionData` for pack expansions; `ObjCMessageExpr` stores either a selector or method pointer in `SelectorOrMethod` via `reinterpret_cast<uintptr_t>`.
- Dependencies: relies on `ASTContext` allocation, `computeDependence(this)` from `ComputeDependence.h`, `SelectorLocationsKind`, `TypeSourceInfo`, `ObjCMethodDecl`, and LLVM utilities like `llvm::copy` / `llvm_unreachable`.
- Integration role: these routines finalize AST node memory layout and semantic metadata after Sema builds Objective-C expressions; `getCallReturnType` bridges `instancetype` back to expression type, which matters to later type-dependent analysis and codegen.
- Risks: selector/method pointer punning is compact but brittle if invariants break; `Create` asserts selector locations for non-implicit messages; `children()` depends on receiver-kind-specific trailing layout; constant-initializer flags for empty literals are manually set in `CreateEmpty`.
- Study notes: pay attention to how non-standard selector locations are stored only when needed, and how receiver-kind switches drive source range, type, and child traversal behavior.
