# Research: sources/llvm-project/clang/tools/libclang/CIndexCodeCompletion.cpp

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CIndexCodeCompletion.cpp`
- Purpose: implements libclang’s code-completion API, from exposing `CXCompletionString` chunks up to running `ASTUnit::CodeComplete`.
- Important symbols: chunk accessors (`clang_getCompletionChunkKind/Text/...`), `AllocatedCXCodeCompleteResults`, `getContextsForContextKind`, `CaptureCompletionResults`, `clang_codeCompleteAt_Impl`, `clang_sortCodeCompletionResults`.
- Dependencies: `clang::CodeCompleteConsumer`, `CodeCompletionString`, `Sema`, `ASTUnit`, `DiagnosticsEngine`, `SourceManager`, `FixItHint`, `CrashRecoveryContext`, and libclang wrappers like `CXStoredDiagnostic`, `cxloc`, `cxstring`.
- Integration role: owns result/dynamic memory outside TU lifetime, maps Clang completion context kinds to public `CXCompletionContext_*` flags, packages diagnostics/fix-its/container metadata for consumers.
- Risks: heavy manual ownership (`Results`, temp buffers, wrappers) and C-style casts; completion strings depend on allocators kept alive explicitly via `CachedCompletionAllocator`; crash recovery marks TU unsafe to free on failure; optional UDP logging path contains separate platform-specific behavior.
- Study notes: the most important path is `clang_codeCompleteAt` -> crash recovery -> `_Impl` -> `AST->CodeComplete` -> `CaptureCompletionResults::ProcessCodeCompleteResults`; sorting is purely typed-text based and intentionally stable.
