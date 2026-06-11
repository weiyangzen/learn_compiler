# Research: sources/llvm-project/clang/lib/Frontend/ASTMerge.cpp

Source group: `group-004914-6573adb3f50f`
Grouped report: `Docs/researches/groups/group-004914-6573adb3f50f_research.md`

## `sources/llvm-project/clang/lib/Frontend/ASTMerge.cpp`
Purpose: implements `ASTMergeAction`, a frontend action adaptor that imports declarations from external AST files before running another action.

Important symbols/configuration:
- `BeginSourceFileAction()` forwards current input/AST unit/compiler instance into the adapted action.
- `ExecuteAction()` loads each AST file with `ASTUnit::LoadFromASTFile`, creates one shared `ASTImporterSharedState`, imports top-level decls with `ASTImporter`, and forwards imported decls to the active `ASTConsumer`.
- Skips re-importing `__va_list_tag` and `__builtin_va_list`.
- Capability queries (`usesPreprocessorOnly`, `hasPCHSupport`, etc.) delegate to `AdaptedAction`.

Dependencies:
- Depends on `ASTUnit`, `ASTImporter`, diagnostics, `CompilerInstance`, and `FrontendAction` infrastructure.

Integration role:
- Acts as a wrapper around an existing frontend action so merged AST contents appear as if they were additional top-level declarations for the current compilation.

Risks:
- Import failures are silently consumed with `llvm::consumeError`, so merge loss is non-fatal but potentially opaque.
- Imported declarations are immediately handed to the consumer; ordering and semantic interaction depend on importer correctness.

Study notes:
- The shared importer state across AST files is important; it preserves cross-import consistency.
- `ExecuteAction()` is the only nontrivial method; the rest is adapter plumbing.
