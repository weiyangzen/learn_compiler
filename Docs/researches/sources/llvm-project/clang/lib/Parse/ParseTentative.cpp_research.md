# Research: sources/llvm-project/clang/lib/Parse/ParseTentative.cpp

Source group: `group-004957-461cb91e3e89`
Grouped report: `Docs/researches/groups/group-004957-461cb91e3e89_research.md`

## `sources/llvm-project/clang/lib/Parse/ParseTentative.cpp`
- Purpose: implements tentative parsing and syntactic disambiguation for C++, especially declaration-vs-expression, type-id-vs-expression, function declarator-vs-constructor-style initializer, template argument list detection, and attribute-vs-ObjC/lambda ambiguity.
- Key symbols: `isCXXDeclarationStatement`, `isCXXSimpleDeclaration`, `isCXXTypeId`, `isCXXFunctionDeclarator`, `TryParseDeclarator`, `TryParseParameterDeclarationClause`, and `isCXXDeclarationSpecifier` form the core decision tree.
- Tentative parsing model: uses `RevertingTentativeParsingAction` / `TentativeParsingAction` to speculatively consume tokens, inspect grammar shape, then revert or commit without corrupting the real parser stream.
- Declarator disambiguation: `TryParseDeclarator`, `TryParseFunctionDeclarator`, `TryParseBracketDeclarator`, and `TryParsePtrOperatorSeq` recognize whether a token sequence can be a declarator while intentionally not building AST nodes.
- Declaration-specifier classification: `isCXXDeclarationSpecifier` is the largest classifier, handling annotations, builtins, cv/storage/function specifiers, GNU/MS/OpenCL/HLSL extensions, placeholder constraints, missing-`typename` cases, and Objective-C protocol-qualified types.
- Special ambiguity handling: `isCXX11AttributeSpecifier` distinguishes `[[attr]]` from ObjC message sends and lambdas; `isTemplateArgumentList` and `isExplicitBool` resolve narrower grammar conflicts; `ConditionDeclarationOrInitStatementState` tracks condition/init-statement/for-range possibilities.
- Dependencies: built on parser token APIs, semantic name classification / typo correction hooks, RAII rollback helpers, template annotation types, and language-option gates for C++11/17/20/23, ObjC, MSVC, OpenCL, HLSL, and GNU extensions.
- Integration role: this file is parser infrastructure rather than end-user syntax handling; other parse routines call into it when the grammar alone is insufficient and a fast speculative parse is needed before committing to a branch.
- Risks / edge cases: correctness depends on conservative heuristics, especially around invalid code and unresolved names; several comments note known incompleteness (`TryParseSimpleDeclaration` initializer limits, template-argument ambiguity limits, attribute/lambda disambiguation cost); wrong tentative outcomes can cascade into misleading diagnostics.
- Study notes: start with `isCXXDeclarationSpecifier` and `TryParseDeclarator`, then trace callers like `isCXXSimpleDeclaration` and `isCXXTypeId`; this file explains much of Clang’s “parse first, recover later” strategy for C++’s ambiguous grammar.
