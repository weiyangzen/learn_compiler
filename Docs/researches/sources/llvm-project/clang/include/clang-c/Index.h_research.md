# Research: sources/llvm-project/clang/include/clang-c/Index.h

Source group: `group-004761-3e51f2982bb0`
Grouped report: `Docs/researches/groups/group-004761-3e51f2982bb0_research.md`

## `sources/llvm-project/clang/include/clang-c/Index.h`
Purpose: primary public `libclang` C API surface for parsing, indexing, traversing, querying, tokenizing, rewriting-related TU state, code completion, and symbol/type introspection without exposing Clang’s C++ internals. It is ABI-oriented: opaque handles (`CXIndex`, `CXTranslationUnit`, `CXTargetInfo`, `CXModule`, `CXRewriter` elsewhere) and POD structs/enums dominate.

Important symbols/configuration:
- Versioning macros: `CINDEX_VERSION_MAJOR 0`, `CINDEX_VERSION_MINOR 64`, encoded/stringified variants. This is the compatibility contract for consumers.
- Core lifecycle: `clang_createIndex`, `clang_createIndexWithOptions`, `clang_disposeIndex`, TU creation/parsing/saving/reparsing/disposal APIs.
- `CXIndexOptions` is a versioned struct keyed by `Size`; options include background thread priority policy, PCH handling, preamble storage path, and invocation logging path.
- Huge enum inventory defines stable integer identities for AST kinds and ABI-visible taxonomy: `CXCursorKind`, `CXTypeKind`, `CXCallingConv`, `CXTranslationUnit_Flags`, `CXCodeComplete_Flags`, `CXCompletionContext`, indexing roles/options, etc.
- Many APIs explicitly return sentinel/error values instead of exceptions: null cursors/types, `-1`, `ULLONG_MAX`, `CXErrorCode`, `CXSaveError`, `CXTypeLayoutError`.

Dependencies:
- Pulls in other public C headers for diagnostics, files, source locations, strings, build/extern/platform macros.
- `CINDEX_LINKAGE` and `LLVM_CLANG_C_EXTERN_C_BEGIN/END` make the declarations cross-platform and C/C++ safe.

Integration role:
- This header is the stable FFI boundary for IDEs, indexers, code intelligence tools, bindings in other languages, and ABI-sensitive binary consumers.
- It ties together many subsystems: source management, diagnostics, AST cursors/types, code completion, module inspection, inline asm inspection, symbol indexing callbacks, tokenization, and misc utility/version queries.

Risks:
- ABI fragility if consumers hardcode enum values or struct layouts incorrectly; `CXIndexOptions.Size` must be initialized exactly as documented.
- Many APIs require strict lifetime discipline: e.g. translation units must outlive cursors/locations/tokens/target info; strings/diagnostics/resource-usage objects need disposal.
- Sentinel-return APIs are easy to misuse if caller skips cursor/type kind validation.
- Deprecations remain in the ABI (`clang_CXIndex_setGlobalOptions`, remapping APIs, old binary operator helpers), so wrappers must distinguish modern vs legacy entry points.
- Header is extensive and mixes multiple conceptual layers; binding generators need careful filtering and ownership modeling.

Study notes:
- Read by subsystem: index/TU lifecycle, cursor/type APIs, traversal, completion, indexing callbacks. Treat it as several APIs in one file.
- Watch recurring patterns: opaque handle + create/dispose; “same as X but returns error code”; bitmask enums; null/invalid sentinels.
- The numeric cursor/type enums are effectively protocol values for tooling interoperability and should be preserved exactly in bindings.
