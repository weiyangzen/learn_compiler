# Research: sources/llvm-project/clang/lib/Sema/SemaCodeComplete.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Sema/SemaCodeComplete.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaCodeComplete.cpp/chunk-4d3de1e50a4b-00001-of-00002_research.md` |
| 2 | 262144-421756 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaCodeComplete.cpp/chunk-4d3de1e50a4b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-4d3de1e50a4b-00001-of-00002`

## `sources/llvm-project/clang/lib/Sema/SemaCodeComplete.cpp` Chunk 1/2

**Purpose:** Implements much of Clang Sema-side code completion: collecting visible declarations, filtering/prioritizing them by context, formatting completion strings/signature help, and producing language construct completions for C/C++/Objective-C.

**Important symbols and logic:**

- `ResultBuilder`: central accumulator for `CodeCompletionResult`s. Tracks result uniqueness via `AllDeclsFound`, hides shadowed names via `ShadowMaps`, adjusts priorities, and handles filters such as `IsOrdinaryName`, `IsType`, `IsMember`, `IsObjCMessageReceiver`, etc.
- `ShadowMapEntry`: optimized storage for one or many declarations with the same name in a scope. Used to model hiding/redeclaration behavior.
- `PreferredTypeBuilder`: computes expected/preferred expression types from return statements, variable initializers, designated initializers, function args, unary/binary ops, casts, conditions, etc.
- `getSimplifiedTypeClass()` and `getDeclUsageType()`: classify declaration usage types for priority boosts when completion matches the expected type.
- `MaybeAddConstructorResults()`: expands class/class-template completion into constructor results when constructor completions are wanted.
- `CodeCompletionDeclConsumer`: adapts `VisibleDeclConsumer` lookup callbacks into completion results, including access checks.
- `AddOrdinaryNameResults()`: emits keyword/code-pattern completions by parser context, including namespaces, classes, templates, statements, expressions, Objective-C constructs, C++20 modules/concepts/coroutines, casts, loops, returns, etc.
- `CreateCodeCompletionString*`: formats macros, declarations, function templates, ObjC methods, templates, override stubs, result types, qualifiers, parameters, default args, and comments.
- Signature help path:
  - `OverloadCandidate::CreateSignatureString()`
  - `ProduceCallSignatureHelp()`
  - `ProduceConstructorSignatureHelp()`
  - `ProduceTemplateArgumentSignatureHelp()`
  - overload candidates are sorted with `isBetterOverloadCandidate`.
- Member completion path:
  - `CodeCompleteMemberReferenceExpr()`
  - `AddRecordMembersCompletionResults()`
  - ObjC property/ivar support via `AddObjCProperties()`.
- C++20 concept-aware dependent member hints:
  - `ConceptInfo` walks associated constraints and `requires` expressions to infer likely members of constrained template parameters.

**Dependencies:**

- Heavy Clang AST/Sema dependencies: declarations, expressions, type locs, templates, Objective-C AST nodes, concepts, overload resolution, lookup, scopes, diagnostics-adjacent fix-its.
- Preprocessor dependencies: macro enumeration, macro definitions, header/module search, source text extraction for default args.
- LLVM ADTs: `SmallVector`, `SmallPtrSet`, `DenseMap`, `StringMap`, `PointerUnion`, `SmallBitVector`, `StringSwitch`, sorting/utilities.
- ABI/tooling relevance: maps `Decl` kinds to `CXCursorKind` for libclang-facing completion results; formats source-level signatures and macro invocations.

**Integration role:**

This file bridges parser/Sema completion entrypoints to `CodeCompleteConsumer`. It performs semantic lookup, context classification, result construction, filtering, ranking, and final dispatch through `ProcessCodeCompleteResults()` or `ProcessOverloadCandidates()`.

**Risks and edge cases visible here:**

- Name hiding and qualification are subtle, especially C vs C++, tag namespaces, Objective-C protocols, using shadows, base classes, and hidden-but-qualifiable declarations.
- Completion priority depends on expected type, selector match, object qualifiers, base-class origin, and macro heuristics; small changes can reorder large completion sets.
- C++ explicit object parameters are handled specially in parameter formatting and member filtering.
- Concept-derived completions are heuristic and intentionally incomplete; comments note unsupported cases like richer substitutions and template-dependent nested names.
- Source extraction for default arguments can fail or return inconsistent text; code defensively handles invalid/empty ranges.
- ObjC block placeholder formatting depends on recovering useful `TypeLoc`s through typedefs/qualified/attributed types.
- Signature help intentionally skips or simplifies some cases, including variadic templates, initializer-list constructors, dependent calls, and some aggregate brace-elision behavior.

**Study notes:**

- Start with `ResultBuilder::AddResult()` / `MaybeAddResult()` to understand deduplication, hiding, and priority adjustment.
- Then follow public `SemaCodeCompletion::CodeComplete*` entrypoints to see which filters and contexts are chosen.
- Completion rendering is separate from result collection: `CodeCompletionResult::createCodeCompletionStringForDecl()` is the main formatting path.
- For member access behavior, read `CodeCompleteMemberReferenceExpr()` together with `AddRecordMembersCompletionResults()` and `ConceptInfo`.
- For signature help, follow `ProduceCallSignatureHelp()` and `ProduceConstructorSignatureHelp()` into `OverloadCandidate::CreateSignatureString()`.

### Chunk 2: `chunk-4d3de1e50a4b-00002-of-00002`

## `sources/llvm-project/clang/lib/Sema/SemaCodeComplete.cpp`

This chunk implements many context-specific Clang semantic code-completion entry points, mostly in `SemaCodeCompletion`. It builds `CodeCompletionContext`s, populates `ResultBuilder`s, performs semantic lookup through `SemaRef`, and forwards results through `HandleCodeCompleteResults`.

Important visible areas:

- C/C++ completions:
  - `CodeCompleteOffsetOfDesignator` completes fields for `offsetof`, including inherited fields and fields exposed through `using`.
  - `CodeCompleteInitializer` prefers the initialized declaration’s type and ignores the declaration itself.
  - `CodeCompleteKeywordAfterIf` and `CodeCompleteAfterIf` add `constexpr`, `consteval`, `else`, and `else if` patterns depending on language mode and code-pattern settings.
  - `CodeCompleteQualifiedId` handles `a::b::`-style completion, including invalid scope specifiers, dependent nested-name-specifiers, concept-constrained type parameters, declaration-context simulation, and override-call suggestions.
  - `CodeCompleteUsing`, `CodeCompleteUsingDirective`, namespace completions, operator-name completions, constructor initializer completions, lambda capture completions, and `= default` / `= delete` suggestions are all implemented here.

- Objective-C completions:
  - Directive, visibility, statement, expression, property attribute, getter/setter, protocol/interface/category/implementation, message-send, selector, method declaration, property synthesis, and KVC/KVO accessor completions are covered.
  - Helpers such as `AddObjCMethods`, `FindImplementableMethods`, `AddSuperSendCompletion`, and `AddObjCKeyValueCompletions` traverse Objective-C containers, protocols, categories, superclasses, implementations, and global method pools.
  - Selector de-duplication uses `VisitedSelectorSet`; implementable method tracking uses `KnownMethodsMap`.

- Preprocessor and include completions:
  - `CodeCompletePreprocessorDirective` emits directive patterns including conditionals, include/import/include_next, define/undef, diagnostics, pragma, and C23 `#embed`.
  - `CodeCompletePreprocessorMacroName` and `CodeCompletePreprocessorExpression` complete macros and `defined(...)`.
  - `CodeCompleteIncludedFile` enumerates include directories via Clang header search and VFS, handles quoted vs angled includes, frameworks, system headers, extensionless headers, symlinks, deduplication, and caps very large directories at 2500 entries.

Key dependencies and integration points:

- Uses Clang semantic infrastructure: `Sema`, `Scope`, `DeclContext`, `LookupVisibleDecls`, `LookupQualifiedName`, `RequireCompleteDeclContext`, `ASTContext`, `QualType`, `ParsedType`, and many AST declaration classes.
- Uses code completion infrastructure: `CodeCompleteConsumer`, `CodeCompletionContext`, `CodeCompletionResult`, `CodeCompletionBuilder`, `CodeCompletionAllocator`, `CodeCompletionTUInfo`, and local `ResultBuilder` filters.
- Uses preprocessor/header infrastructure: `Preprocessor`, macro tables, `HeaderSearch`, `DirectoryLookup`, `FileManager`, and `llvm::vfs::FileSystem`.
- Language behavior is gated by `LangOptions`: `CPlusPlus11/17/20/23`, `C23`, `ObjC`, `Modules`, `ObjCWeak`, GC mode, and code-pattern availability.
- Consumer behavior is controlled by `CodeCompleter` flags such as `includeGlobals()`, `includeMacros()`, `loadExternal()`, `includeCodePatterns()`, and `includeNamespaceLevelDecls()`.

Risks and edge cases visible in this chunk:

- Some functions explicitly check `CodeCompleter`, while many assume it is non-null before dereferencing; callers likely enforce this, but this chunk itself is not uniform.
- Objective-C global method pool loading can force external selector reads, which may be expensive.
- Include-file completion does filesystem enumeration and symlink status checks; it mitigates huge directories with a 2500-entry cap.
- `CodeCompleteQualifiedId` has a FIXME noting a dead-looking `template` completion path because results are checked for emptiness before adding.
- Completion ranking and filtering are highly context-sensitive; small changes to priorities, ignored decls, or scope entry/exit can alter user-visible ordering.
- Several Objective-C helpers recursively walk protocols, categories, implementations, and superclasses, so selector de-duplication is essential to avoid duplicate completions.

Study notes:

- Most routines follow the same pattern: construct `ResultBuilder`, optionally enter a scope, add semantic lookup results and synthetic patterns, exit scope, then call `HandleCodeCompleteResults`.
- `CodeCompletionBuilder` chunks distinguish typed text, placeholders, informative text, result types, punctuation, horizontal space, and vertical space.
- The chunk shows how Clang completion blends AST-aware lookup with hand-authored language patterns.
- Objective-C completion is notably richer than simple lookup: it infers receiver types, suggests `super` forwarding calls, synthesizes KVC/KVO accessors, and uses selector prefixes already typed by the user.
- Include completion is ABI/tooling-relevant in the sense that it depends on Clang’s virtual filesystem and header search model rather than raw host filesystem paths alone.
