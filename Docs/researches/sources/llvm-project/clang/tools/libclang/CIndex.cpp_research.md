# Research: sources/llvm-project/clang/tools/libclang/CIndex.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/tools/libclang/CIndex.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/tools/libclang/CIndex.cpp/chunk-d78adc18ab69-00001-of-00002_research.md` |
| 2 | 262144-350201 | `Docs/researches/chunks/sources/llvm-project/clang/tools/libclang/CIndex.cpp/chunk-d78adc18ab69-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d78adc18ab69-00001-of-00002`

## `sources/llvm-project/clang/tools/libclang/CIndex.cpp`

**Purpose:** Implements major libclang C API entry points and cursor traversal/indexing behavior. This chunk covers translation-unit construction/parsing/reparse/save, source range conversion, cursor visitation, cursor spelling/location/reference/definition queries, file APIs, printing policies, expression evaluation, OpenMP/OpenACC traversal support, and the beginning of token APIs.

**Important symbols/configuration:**  
`cxtu::MakeCXTranslationUnit` owns `ASTUnit` inside `CXTranslationUnitImpl` and initializes libclang-side pools/state. `CursorVisitor` is central: `Visit`, `VisitChildren`, `VisitDeclContext`, `Visit(const Stmt *)`, `RunVisitorWorkList`, and many `Visit*` overloads translate Clang AST nodes into `CXCursor` callbacks. Region filtering uses `RangeCompare`, `LocationCompare`, `RegionOfInterest`, `getRawCursorExtent`, and `getFullCursorExtent`. `clang_createIndex_Impl` configures crash recovery, target initialization, diagnostics behavior, and background priority flags via options or `LIBCLANG_BGPRIO_INDEX` / `LIBCLANG_BGPRIO_EDIT`. Crash recovery can be disabled with `LIBCLANG_DISABLE_CRASH_RECOVERY`; resource usage is printed under `LIBCLANG_RESOURCE_USAGE`.

**Dependencies:**  
This file is tightly coupled to Clang AST, Sema-facing AST nodes, preprocessing records, source management, diagnostics, ASTUnit, PCH/container operations, OpenMP/OpenACC clause models, and LLVM support utilities such as `CrashRecoveryContext`, `ManagedStatic`, VFS, threading, target initialization, and raw streams. It also depends heavily on local libclang helpers: `CXCursor.h`, `CXSourceLocation.h`, `CXString.h`, `CXTranslationUnit.h`, `CXType.h`, `CursorVisitor.h`, diagnostics wrappers, and cursor factory/accessor helpers in `clang::cxcursor`.

**Integration role:**  
This is a bridge layer between Clang’s C++ AST representation and the stable C-facing libclang ABI. Public C APIs such as `clang_parseTranslationUnit2FullArgv`, `clang_reparseTranslationUnit`, `clang_getCursor`, `clang_visitChildren`, `clang_getCursorSpelling`, `clang_getCursorDefinition`, `clang_getFileContents`, and printing-policy APIs convert opaque C handles into Clang internals and back. Traversal intentionally preserves source order for many constructs, including constructor initializers, declaration groups, OpenMP/OpenACC clauses, template arguments, Objective-C containers, and statement children.

**Notable implementation details:**  
Traversal uses both recursive visitor methods for declarations/type locations and an explicit `VisitorWorkList` for statements/attributes to avoid deep recursion. Worklist jobs encode specific follow-up visits such as declaration refs, member expr parts, template arguments, nested-name specifiers, lambda parts, concept requirements, OpenMP/OpenACC clauses, and post-children callbacks. Source ranges are normalized for libclang clients: token ranges are converted to half-open ranges via `Lexer::MeasureTokenLength`, with macro expansion handling. Preamble/main-file mapping is handled when visiting preprocessing entities, especially when a region crosses the preamble boundary.

**Risks / sharp edges:**  
Several paths rely on Clang AST invariants and use `assert`, `cast`, or `llvm_unreachable`; malformed cursors or unexpected AST shapes can crash in debug builds. ABI/versioning is explicit for `CXIndexOptions`: this chunk currently rejects sizes not exactly equal to `sizeof(CXIndexOptions)`, despite comments discussing older-version support. `clang_disposeTranslationUnit` intentionally leaks/discards unsafe-to-free AST units, which avoids crashes but can retain memory. Cursor equality clears declaration cursor metadata before comparison, reflecting a known hack around declaration groups. Many ObjC and multi-declarator cases have special-case logic to avoid later cursors overriding earlier source positions.

**Study notes:**  
To understand libclang cursor behavior, start with `clang_getCursor`, `cxcursor::getCursor`, `GetCursorVisitor`, and `CursorVisitor::visitFileRegion`. For traversal order, study `VisitChildren`, declaration `Visit*` methods, then the worklist classes under “Data-recursive visitor methods.” For translation-unit lifecycle, follow `clang_createIndex_Impl`, `clang_parseTranslationUnit_Impl`, `clang_reparseTranslationUnit_Impl`, `clang_saveTranslationUnit_Impl`, and `clang_disposeTranslationUnit`. For ABI-facing string/range ownership, watch `cxstring::createDup/createRef/createEmpty` and `cxloc::translateSourceRange`.

### Chunk 2: `chunk-d78adc18ab69-00002-of-00002`

## `sources/llvm-project/clang/tools/libclang/CIndex.cpp`

**Purpose:** This chunk implements a large part of libclang’s C API for token text/location/extent, tokenization, semantic token annotation, cursor metadata queries, module/header queries, C++/ObjC/GCC-asm introspection, translation-unit memory accounting, skipped preprocessor ranges, safe execution, logging, and operator-kind spelling.

**Important symbols/configuration:**
- Token APIs: `clang_getTokenSpelling`, `clang_getTokenLocation`, `clang_getTokenExtent`, `clang_getToken`, `clang_tokenize`, `clang_disposeTokens`.
- Token annotation: `AnnotateTokensWorker`, `MarkMacroArgTokensVisitor`, `annotatePreprocessorTokens`, `clang_annotateTokensImpl`, `clang_annotateTokens`.
- Cursor queries: linkage, visibility, language, TLS, storage class, semantic/lexical parent, ObjC properties/qualifiers, C++ constructors/methods/records, enum scopedness, IBOutlet collection type.
- ABI-facing resource APIs: `clang_getCXTUResourceUsage`, `clang_disposeCXTUResourceUsage`, `clang_getSkippedRanges`, `clang_getAllSkippedRanges`, `clang_disposeSourceRangeList`.
- Runtime knobs: `LIBCLANG_NOTHREADS`, `LIBCLANG_BGPRIO_DISABLE`, `SafetyStackThreadSize`, `CXGlobalOpt_ThreadBackgroundPriorityForEditing`.

**Dependencies:** Heavily integrates with Clang internals: `ASTUnit`, `ASTContext`, `SourceManager`, `Lexer`, `Preprocessor`, `PreprocessingRecord`, `CursorVisitor`, `Decl`/`Stmt`/`Expr` subclasses, `MacroInfo`, `RawComment`, `Module`, `HeaderSearch`, and LLVM utilities such as `SmallVector`, `StringSwitch`, `CrashRecoveryContext`, `safe_malloc`, `ManagedStatic`, and thread priority support.

**Integration role:** This is a C ABI bridge over Clang’s C++ AST and preprocessing model. It translates internal locations/ranges/cursors into stable `CX*` handles, manages C-compatible allocation/disposal contracts, and adds defensive wrappers around AST traversal with concurrency checks and crash recovery. The token annotator connects raw lexer output with semantic cursors, including special handling for preprocessing records, macro expansions, macro arguments, attributes, Objective-C context-sensitive keywords, and overloaded C++ call/subscript operators.

**Risks and edge cases:**
- Tokenization explicitly refuses ranges spanning multiple files.
- `CXToken::ptr_data` stores different pointer meanings by token kind, so misuse can become ABI-fragile.
- Macro handling is subtle: `int_data[3]` is repurposed to mark function macro argument expanded locations.
- Annotation traversal uses crash recovery and an enlarged stack because recursive cursor visiting can blow the stack.
- Preprocessor annotation re-lexes raw source and uses `goto reprocess`, making directive boundary behavior important.
- Availability merging mutates effective `AvailabilityAttr` objects while deduplicating platform entries.
- Many APIs return empty/null/default values instead of diagnostics when cursors or translation units are invalid.

**Study notes:** Read this chunk as libclang’s “semantic projection” layer: it does not own the AST, but exposes selected AST, preprocessor, module, comment, and memory data through C-safe wrappers. Pay particular attention to ownership conventions: tokens use `safe_malloc` plus `clang_disposeTokens`, resource usage stores a released `std::vector` behind `void *`, source range lists use `new[]`, and many strings require `clang_disposeString`.
