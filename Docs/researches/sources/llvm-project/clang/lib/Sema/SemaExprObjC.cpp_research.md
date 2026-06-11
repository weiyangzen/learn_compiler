# Research: sources/llvm-project/clang/lib/Sema/SemaExprObjC.cpp

Source group: `group-004970-deefefb14c15`
Grouped report: `Docs/researches/groups/group-004970-deefefb14c15_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaExprObjC.cpp`
- Purpose: semantic analysis for Objective-C expressions in Clang Sema. This file builds and validates ObjC AST nodes for string/numeric/boxed literals, collection literals, `@encode`, `@selector`, `@protocol`, availability checks, property refs, message sends, ivar refs, and ARC/CF bridging conversions.
- Important symbols/configuration:
  - Literal construction: `ParseObjCStringLiteral`, `BuildObjCStringLiteral`, `BuildObjCNumericLiteral`, `BuildObjCBoxedExpr`, `BuildObjCArrayLiteral`, `BuildObjCDictionaryLiteral`, `CheckObjCCollectionLiteralElement`, `CheckObjCNumberExpressionIsConstant`.
  - ObjC runtime/API lookup: `LookupObjCInterfaceDeclForLiteral`, `getNSNumberFactoryMethod`, `validateBoxingMethod`, `ValidateObjCLiteralInterfaceDecl`, `ClassKindFromLiteralKind`.
  - Message send typing/checking: `BuildClassMessage`, `BuildInstanceMessage`, `CheckMessageArgumentTypes`, `getBaseMessageSendResultType`, `getMessageSendResultType`, `LookupMethodInObjectType`, `LookupMethodInQualifiedType`.
  - Selector/protocol/property handling: `ParseObjCSelectorExpression`, `ParseObjCProtocolExpression`, `HandleExprPropertyRefExpr`, `ActOnClassPropertyRefExpr`, `getObjCMessageKind`.
  - ARC/bridging: `classifyTypeForARCConversion`, `ARCCastChecker`, `CheckObjCConversion`, `BuildObjCBridgedCast`, `CheckTollFreeBridgeCast`, `CheckObjCBridgeRelatedConversions`, `diagnoseARCUnbridgedCast`, `stripARCUnbridgedCast`.
  - Lang options materially change behavior: `ObjCAutoRefCount`, `ObjCConstantLiterals`, `ConstantNSNumberLiterals`, `ConstantNSArrayLiterals`, `ConstantNSDictionaryLiterals`, `DebuggerObjCLiteral`, `DebuggerSupport`, `NoConstantCFStrings`, `ObjCWeak`, `CPlusPlus`.
- Dependencies:
  - Heavy use of `ASTContext`, ObjC AST decl/expr nodes, `InitializationSequence`, `InitializedEntity`, lookup APIs, selector tables, diagnostics, and `NSAPI`.
  - Uses Cocoa/Foundation naming conventions via `clang/Analysis/DomainSpecific/CocoaConventions.h`.
  - Uses `llvm::APFloat`, UTF-8 validation, and source-edit fix-it support for diagnostics/refactors.
- Integration role:
  - Central semantic gate between ObjC parser output and well-typed AST nodes.
  - Caches resolved Foundation classes/methods (`NSNumberDecl`, `NSArrayDecl`, `NSDictionaryDecl`, `NSStringDecl`, `NSValueDecl`, method caches) so later semantic actions reuse resolved declarations.
  - Encodes ABI/runtime-sensitive behavior: constant literal eligibility, direct-method restrictions, ARC ownership transitions, weak-use tracking, designated initializer rules, and selector legality.
- Risks:
  - Behavior is highly option-sensitive; small changes around ARC/debugger/constant-literal flags can silently alter diagnostics or AST shape.
  - Many recovery paths synthesize stub methods/classes in debugger mode; this improves resilience but can hide missing-definition assumptions.
  - Constant-literal determination is conservative and subtle, especially for NSNumber/collection literals and UTF-8 string boxing.
  - Bridging code mixes source classification, ownership reasoning, and fix-it generation; regressions here can produce incorrect ARC diagnostics or unsafe ownership transformations.
  - Message-send result typing has nullability propagation and `instancetype` special cases; changes can affect overload resolution, diagnostics, and static analysis downstream.
- Study notes:
  - Read in layers: literals/boxing first, then message sends, then ARC bridging.
  - The most cross-cutting logic is `CheckMessageArgumentTypes` plus `BuildClassMessage` / `BuildInstanceMessage`; many ObjC semantic rules converge there.
  - `ARCCastChecker` is effectively a whitelist engine for implicit ARC bridging exceptions.
  - Duplicate-key checking in dictionary literals is intentionally partial: string keys and integer-like boxed keys only.
  - `FindCompositeObjCPointerType` is a useful entry point for ObjC-specific conditional-expression type merging.
