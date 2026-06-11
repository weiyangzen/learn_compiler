# Research: sources/llvm-project/clang/lib/Parse/ParseObjc.cpp

Source group: `group-004954-f970af5bddbd`
Grouped report: `Docs/researches/groups/group-004954-f970af5bddbd_research.md`

## `sources/llvm-project/clang/lib/Parse/ParseObjc.cpp`

Purpose: implements Clang parser support for Objective-C declarations, types, methods, statements, expressions, literals, and message sends, then hands parsed structures to `Sema`/`SemaObjC`.

- Important entry points:
  - `ParseObjCAtDirectives` dispatches top-level `@...` directives such as `@interface`, `@protocol`, `@implementation`, `@class`, `@end`, property impl directives, and `@import`.
  - `ParseObjCAtInterfaceDeclaration`, `ParseObjCAtProtocolDeclaration`, `ParseObjCAtImplementationDeclaration` are the main container parsers.
  - `ParseObjCInterfaceDeclList` parses contents of interfaces/protocols/categories, including methods, properties, nested declarations, and `@required/@optional`.
  - `ParseObjCMethodDecl`, `ParseObjCMethodPrototype`, `ParseObjCMethodDefinition` parse selector syntax, parameter types, optional C-style variadics, and defer method bodies.
  - Expression/statement parsers include `ParseObjCAtStatement`, `ParseObjCAtExpression`, `ParseObjCMessageExpression`, `ParseObjCArrayLiteral`, `ParseObjCDictionaryLiteral`, `ParseObjCBoxedExpr`, `ParseObjCSelectorExpression`, `ParseObjCProtocolExpression`, `ParseObjCEncodeExpression`.
- Important symbols/configuration:
  - `ObjCTypeParamListScope` is RAII for pushing/popping Objective-C generic type parameter scope via `SemaObjC`.
  - `CurParsedObjCImpl` and `ObjCImplParsingDataRAII` manage deferred parsing of method/function bodies inside `@implementation`, default property synthesis, and late replay through `ParseLexedObjCMethodDefs`.
  - `SkipBodyInfo` + ODR checks (`ODRDiagsEmitter`, `ActOnDuplicateODRHashDefinition`) support duplicate definition merging/diagnostics for interfaces/protocols.
  - `MaybeSkipAttributes`, `MaybeParseAttributes`, `addContextSensitiveTypeNullability`, `ParseObjCPropertyAttribute`, `diagnoseRedundantPropertyNullability` handle GNU/C++11 attrs and Objective-C nullability/property metadata.
  - Parsing behavior is gated by language options such as `ObjC`, `Modules`, `DebuggerSupport`, `CPlusPlus`, `CPlusPlus11`.
- Dependencies:
  - Heavy parser/sema coupling through `Actions`, especially `Actions.ObjC()` for semantic creation/lookup/diagnostics.
  - Uses parser infrastructure like `BalancedDelimiterTracker`, `ParseScope`, `SkipUntil`, `TryConsumeToken`, `ParseTypeName`, `ParseDeclarationOrFunctionDefinition`.
  - Depends on preprocessor/token utilities (`PP`, selector table, identifier table, token lookahead) and AST types (`ObjCInterfaceDecl`, `ObjCProtocolDecl`, `ParmVarDecl`, `Expr`, `Stmt`).
- Integration role:
  - This is the boundary from token stream to semantic Objective-C AST nodes.
  - It also bridges Objective-C++ cases, especially message receiver parsing (`ParseObjCXXMessageReceiver`) and delayed parsing of method bodies that may contain C++ constructs.
  - Error recovery is embedded everywhere so malformed Objective-C syntax can still let the translation unit continue.
- Risks / tricky areas:
  - Ambiguity resolution is delicate: `<...>` may mean type parameters, type args, or protocol refs; message receivers may be class names or expressions; selector pieces can come from operator-like tokens.
  - Deferred body token caching in `StashAwayMethodOrFunctionBodyTokens` / `ParseLexedObjCMethodDefs` is stateful and easy to break with token-stream or scope changes.
  - Recovery paths often mutate tokens or skip until delimiters; regressions here can cause infinite loops or mis-synchronized parsing.
  - Nullability/property handling mixes decl-spec and declarator attributes; incorrect placement can subtly affect AST shape.
- Study notes:
  - Read in flow order: top-level directive dispatch -> container parsers -> method/property parsing -> message/literal parsing.
  - Watch how parser responsibilities stop at syntax disambiguation, then `Actions.ObjC()` resolves semantic meaning.
  - The generic/protocol disambiguation helpers (`parseObjCTypeParamListOrProtocolRefs`, `parseObjCTypeArgsOrProtocolQualifiers`) are central for modern Objective-C syntax.
