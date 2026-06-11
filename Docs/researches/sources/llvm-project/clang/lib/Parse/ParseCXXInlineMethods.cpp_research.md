# Research: sources/llvm-project/clang/lib/Parse/ParseCXXInlineMethods.cpp

Source group: `group-004950-3dd4e21ab13e`
Grouped report: `Docs/researches/groups/group-004950-3dd4e21ab13e_research.md`

## `sources/llvm-project/clang/lib/Parse/ParseCXXInlineMethods.cpp`
- Purpose: implements delayed parsing and token capture for C++ inline member functions, default member initializers, delayed attributes, delayed pragmas, and related class-scope re-entry machinery.
- Important symbols: `ParseCXXDeletedFunctionMessage` and `SkipDeletedFunctionBody` handle `= delete("msg")`; `ParseCXXInlineMethodDef` builds the member decl, handles `=delete` / `=default`, optional body skipping, delayed-template parsing, or caches the body into `LexedMethod`; `ParseCXXNonStaticMemberInitializer` captures in-class member initializer tokens; the `LateParsed*` hierarchy and `LateParsedClass` dispatch later parsing stages; `ReenterTemplateScopeRAII` / `ReenterClassScopeRAII` restore template/class scopes for delayed work.
- Core delayed-parsing flow: `ParseLexedMethodDeclarations` replays cached default args and exception specs with synthetic EOF sentinels and re-entered function/template scopes; `ParseLexedMethodDef` replays cached method bodies into the token stream and parses ctor initializers / try blocks / statement bodies; `ParseLexedMemberInitializer`, `ParseLexedAttribute`, and `ParseLexedPragma` do the same for other deferred constructs.
- Dependencies: heavily coupled to `Parser`, `Preprocessor` token-stream reinjection, `Sema` scope/context RAII helpers, `DeclSpec`, token caching types, and diagnostics.
- Integration role: this file is the parser’s mechanism for handling class members whose full parse must be deferred until more context is available, especially in templates and class scopes.
- Risks: correctness depends on faithfully caching tokens and restoring scope/state; synthetic `tok::eof` sentinels are used throughout as replay terminators, so mismatches can desynchronize parsing; constructor-initializer and initializer caching contain heuristic/template-disambiguation logic and tentative parses, which are fragile around commas, angle brackets, lambdas, and malformed code.
- Study notes: `ConsumeAndStoreUntil`, `ConsumeAndStoreFunctionPrologue`, `ConsumeAndStoreConditional`, and `ConsumeAndStoreInitializer` are general token-capture helpers with balance tracking and recovery heuristics; delayed parsing explicitly enables `this` in contexts like default member initializers and exception specifications where the standard permits it.
