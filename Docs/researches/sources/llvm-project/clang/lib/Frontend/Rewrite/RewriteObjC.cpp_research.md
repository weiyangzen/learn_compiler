# Research: sources/llvm-project/clang/lib/Frontend/Rewrite/RewriteObjC.cpp

Source group: `group-004919-c973824737b9`
Grouped report: `Docs/researches/groups/group-004919-c973824737b9_research.md`

## `sources/llvm-project/clang/lib/Frontend/Rewrite/RewriteObjC.cpp`
Purpose: legacy Objective-C rewriter that lowers ObjC syntax, properties, exceptions, fast enumeration, protocols, ivar access, and blocks into C/C++-ish runtime calls plus emitted metadata. It is only compiled under `CLANG_ENABLE_OBJC_REWRITER` and `CreateObjCRewriter(...)` always instantiates `RewriteObjCFragileABI`, so this file is specifically the fragile ObjC ABI path.

Important symbols/configuration:
- `RewriteObjC : ASTConsumer` owns rewriting state: `Rewriter Rewrite`, `DiagnosticsEngine`, `ASTContext`, main-file pointers, current function/method/global context, caches for rewritten nodes and block captures.
- `RewriteObjCFragileABI` supplies fragile-ABI-specific ivar lowering and metadata emission.
- Hardcoded ABI/runtime knobs: block flags enums, `OBJC_ABI_VERSION = 7`, stret threshold `sizeof(returnType) <= 8`, i386-flavored exception stack layout, section names like `__OBJC`, `__DATA, __cfstring`.
- `InitializeCommon()` and `RewriteObjCFragileABI::Initialize()` synthesize the runtime preamble: ObjC runtime entry points, block runtime structs, fast-enumeration structs, constant-string support, and Microsoft-specific compatibility macros.

Dependencies and integration role:
- Deeply tied to Clang AST and source rewriting APIs: `ASTConsumer`, `ASTContext`, `SourceManager`, `Lexer`, `Rewriter`, many ObjC AST node types.
- Operates in two layers:
  - AST-driven lowering via `RewriteFunctionBodyOrGlobalInitializer()` and helpers like `RewriteMessageExpr`, `RewriteObjCTryStmt`, `RewriteObjCForCollectionStmt`, `RewriteObjCIvarRefExpr`.
  - text-level patching via `InsertText`, `ReplaceText`, `ReplaceStmtWithRange`, plus raw buffer scans with `strchr`/pointer arithmetic.
- Final emission happens in `HandleTranslationUnit()`: rewrite includes/imports, prepend `Preamble`, rewrite implementations, then append generated metadata.

Key rewrite paths:
- Message sends: `SynthMessageExpr()` builds explicit calls to `objc_msgSend`, `objc_msgSendSuper`, `objc_msgSend_stret`, `objc_msgSend_fpret`, with synthesized selector/class/super expressions.
- Properties: implicit getter/setter pseudo-objects become message sends; `@synthesize` accessors may be generated in `RewritePropertyImplDecl()`.
- Blocks: block pointer types become function-pointer syntax, captures become generated impl structs/descriptors/helpers, `__block` vars become `__Block_byref_*` structs, and block invocation becomes indirect `FuncPtr` calls.
- ObjC control flow: `@try/@catch/@finally`, `@throw`, `@synchronized`, and fast enumeration are expanded into explicit runtime scaffolding.
- Metadata: fragile-ABI emission builds `_objc_class`, `_objc_method`, `_objc_protocol`, `_objc_category`, symtab/module records, and protocol-expression globals.

Risks:
- Extremely source-layout-sensitive: many rewrites scan raw source with `strchr`, assume nearby punctuation, and are explicitly weak around macros and multiline constructs.
- Several ABI assumptions are hardcoded and target-specific; comments admit stret and exception-layout limitations.
- Rewriter intentionally leaks synthesized AST nodes in places (“leak for now” comments).
- Rewriting order matters; `DisableReplaceStmtScope` and `ReplacedNodes` exist to avoid double-rewrites and invalid locations.
- Many FIXMEs note unsupported cases: multiline declarations, bitfields, multiple declarators, some ObjC++/CXX try cases, proper qualifier scanning, and exact runtime attributes.

Study notes:
- Good reading path: `HandleTopLevelSingleDecl` -> `HandleDeclInMainFile` -> `RewriteFunctionBodyOrGlobalInitializer` -> `HandleTranslationUnit`.
- The file mixes semantic lowering with textual surgery; understanding failures requires tracking both AST replacement and raw source replacement.
