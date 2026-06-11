# Research: sources/llvm-project/clang/include/clang/Parse/Parser.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/include/clang/Parse/Parser.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/Parse/Parser.h/chunk-8a332a15db67-00001-of-00002_research.md` |
| 2 | 262144-347578 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/Parse/Parser.h/chunk-8a332a15db67-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-8a332a15db67-00001-of-00002`

## `sources/llvm-project/clang/include/clang/Parse/Parser.h`

**Purpose:** Defines Clang’s central `Parser` interface for C-family languages. This chunk covers top-level parsing, token management, diagnostics/recovery, declarations, C++ classes/templates/expressions, Objective-C, HLSL, OpenACC, and part of OpenMP. Implementations are split across `Parse*.cpp` files, with this header acting as the shared contract between lexical preprocessing, parsing, semantic actions, and code completion.

**Important symbols/configuration:**
- `Parser : CodeCompletionHandler` owns parsing state: `Preprocessor &PP`, current `Token Tok`, `Sema &Actions`, diagnostics, delimiter counts, scope cache, language-extension identifiers, and mode flags such as `SkipFunctionBodies`, `OpenMPDirectiveParsing`, and `OpenACCDirectiveParsing`.
- Token APIs include `ConsumeToken`, `ConsumeAnyToken`, `ConsumeParen/Bracket/Brace`, annotation helpers, lookahead helpers, `UnconsumeToken`, and `cutOffParsing`.
- Scope RAII helpers include `ParseScope`, `MultiParseScope`, `ParseScopeFlags`, `DeclaratorScopeObj`, class/Objective-C context switchers, and OpenACC array-section RAII.
- Late parsing machinery includes `LateParsedDeclaration`, `LateParsedAttribute`, `LateParsedTypeAttribute`, `LateParsedClass`, `LexedMethod`, `LateParsedMethodDeclaration`, and `LateParsedMemberInitializer`.
- Grammar entry points include `ParseFirstTopLevelDecl`, `ParseTopLevelDecl`, `ParseExternalDeclaration`, `ParseDeclaration`, `ParseSimpleDeclaration`, `ParseFunctionDefinition`, `ParseTypeName`, declarator parsing, expression parsing, C++ class/member parsing, Objective-C declarations/expressions/statements, HLSL annotations, OpenACC directives, and OpenMP declarative/executable directives.
- Numerous enums model parser decisions and contexts: `ParsedTemplateKind`, `ParenParseOption`, `TentativeCXXTypeIdContext`, `DeclSpecContext`, `AllowDefiningTypeSpec`, `CastParseKind`, `TypoCorrectionTypeBehavior`, `IfExistsBehavior`, and OpenACC parser result states.

**Dependencies:** This header depends heavily on Clang frontend layers: `clang/Lex/Preprocessor.h`, `clang/Lex/CodeCompletionHandler.h`, `clang/Sema/Sema.h`, `SemaCodeCompletion`, `SemaObjC`, `SemaOpenMP`, parser declaration/specifier types, token caches, diagnostics, AST declaration/expression/statement result wrappers, and LLVM utilities such as `SmallVector`, `ArrayRef`, `PointerIntPair`, `SaveAndRestore`, and OpenMP/OpenACC kind definitions.

**Integration role:** `Parser` is the bridge between token streams and semantic analysis. It consumes tokens from `Preprocessor`, manages syntactic ambiguity and delayed parsing, then delegates semantic construction and validation to `Sema`. It also routes preprocessor code-completion callbacks into parser/sema completion behavior. Late parsing is especially important for C++ class completeness rules, default arguments, member initializers, exception specs, and attributes whose arguments depend on class members.

**Risks / sharp edges:**
- Token consumption is stateful and specialized; using `ConsumeToken` on annotations, delimiters, strings, or code-completion tokens violates invariants.
- Delimiter counters and `AngleBrackets.clear(*this)` are tied to recovery/disambiguation behavior, so changes to consumption paths can break template or bracket recovery.
- C++ ambiguity handling relies on tentative parsing and annotation tokens; small changes can affect expression-vs-type disambiguation.
- Late-parsed token caches must preserve correct scope, access, template, and class context; missed RAII setup can produce incorrect semantic lookup.
- Extension-heavy parsing paths overlap: GNU/MS/C23/C++11 attributes, Objective-C message syntax, lambdas, OpenMP attributes, OpenACC var sections, HLSL annotations, and module annotations all compete for similar tokens.
- Error recovery helpers such as `SkipUntil`, `ExpectAndConsume`, and misplaced-module handling are central; overly broad recovery can hide real syntax errors or desynchronize parsing.

**Study notes:**
- Start with the table of contents in `Parser` to map declarations here to implementation files.
- Understand the low-level token model first: `Tok`, lookahead, annotation tokens, and delimiter-specific consumption.
- Then study declaration parsing: `DeclSpecContext`, `ParseDeclarationSpecifiers`, `ParseDeclaratorInternal`, and `ParseDeclGroup`.
- For C++, focus on delayed class parsing and ambiguity routines such as `TryAnnotateTypeOrScopeToken`, `isCXXTypeId`, `ParseOptionalCXXScopeSpecifier`, and template-id parsing.
- For directive parsing, OpenACC/OpenMP paths are embedded in normal declaration/statement parsing rather than isolated preprocess-only handling.

### Chunk 2: `chunk-8a332a15db67-00002-of-00002`

## `sources/llvm-project/clang/include/clang/Parse/Parser.h`

This chunk declares a large portion of Clang’s `Parser` interface for OpenMP clauses, pragma handling, statements, inline asm, C++ templates, and tentative parsing. It is a header-level contract: implementations are explicitly split across files such as `ParsePragma.cpp`, `ParseStmt.cpp`, `ParseStmtAsm.cpp`, `ParseTemplate.cpp`, and `ParseTentative.cpp`.

Important symbols and configuration include `OpenMPClauseKind`, `OpenMPDirectiveKind`, `SemaOpenMP::OpenMPVarListDataTy`, `ParsedStmtContext`, `GNUAsmQualifiers`, `TemplateParameterDepthRAII`, `ParsedTemplateInfo`, `AngleBracketTracker`, `TentativeParsingAction`, `RevertingTentativeParsingAction`, and `TPResult`. The parser relies heavily on Clang infrastructure types: `Token`, `SourceLocation`, `ExprResult`, `StmtResult`, `DeclGroupPtrTy`, `ParsedAttributes`, `CXXScopeSpec`, `NamedDecl`, `TemplateTy`, `ParsedTemplateArgument`, `SmallVector`, and semantic entry points through `Actions` / `Sema`.

The OpenMP section exposes parsing entry points for many clause shapes: single-expression clauses, simple keyword clauses, expression-with-argument clauses, variable-list clauses, interop clauses, mapper/map modifiers, allocator clauses, and directive-specific loop transformation clauses like `looprange`, `sizes`, `counts`, and `permutation`. These declarations show that OpenMP parsing is grammar-aware but delegates semantic construction through `OMPClause *` returns and Sema data structs.

The pragma section owns many `std::unique_ptr<PragmaHandler>` fields and provides lifecycle methods `initializePragmaHandlers()` and `resetPragmaHandlers()`. It covers GCC, MSVC, OpenCL, OpenMP, OpenACC, CUDA, RISC-V, STDC, clang-specific, and attribute pragmas. Handler methods consume annotation tokens produced by preprocessing and translate them into parser or semantic actions.

The statements section defines `ParsedStmtContext` as a bitmask enum controlling whether declarations, standalone OpenMP directives, or GNU statement-expression contexts are allowed. It declares parsers for ordinary C/C++ statements, compound bodies, conditions, control flow, C2y labeled `break` / `continue`, `_Defer`, C++ try/catch, MS SEH, function bodies, and function try blocks. Integration with OpenMP appears in `isForInitDeclaration()`, which calls `Actions.OpenMP().startOpenMPLoop()` when OpenMP is enabled.

The inline asm section supports both GNU extended asm and MS-style asm. `GNUAsmQualifiers` tracks `volatile`, `inline`, and `goto`; parsing routines distinguish GCC-style asm, qualifier lists, operands, and Microsoft token collection. This is ABI/toolchain-relevant because inline assembly parsing affects constraints, clobbers, labels, and target-specific code generation inputs.

The template section tracks parser state for template nesting, delayed template parsing, template-id annotations, unknown template diagnostics, angle-bracket ambiguity recovery, template declarations, template parameters, template arguments, explicit instantiation, and concepts. `AngleBracketTracker` is especially important for diagnostics around mistaken `<` / `>` interpretation, storing nesting counts and candidate expression locations.

The tentative parsing section defines transactional backtracking over tokens and parser state. `TentativeParsingAction` snapshots the current token, preferred type, tentative identifiers, and delimiter nesting counts, then either commits or reverts through the preprocessor backtracking API. This supports C++ ambiguity resolution for declaration-vs-expression cases, type-id detection, enum bases, template argument lists, function declarators, attributes, and operator ids.

Key risks are mostly state-management risks: parser delimiter counters must stay synchronized across tentative parses; template annotation lifetime is guarded by RAII but delayed destruction can leak stale assumptions if misused; OpenMP `ParseOnly` paths must still consume tokens consistently; pragma handlers depend on annotation-token ordering from preprocessing; and C++ disambiguation routines must avoid committing semantic-looking annotations during speculative parses unless intended.

Study notes: read this chunk as the parser’s grammar-facing surface, not behavior. The comments preserve many grammar productions and are valuable for mapping syntax forms to parse entry points. Follow implementation files by section name when studying behavior: OpenMP clause construction, pragma annotation handling, statement recovery, asm operand parsing, template annotation replacement, and tentative parse rollback are the main integration points.
