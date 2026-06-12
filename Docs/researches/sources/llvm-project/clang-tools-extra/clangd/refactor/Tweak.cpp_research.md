# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/Tweak.cpp

## Purpose
Implements clangd's tweak registry plumbing, selection construction, tweak preparation lookup, and conversion from replacements to file edits.

## Important APIs/data structures
- Instantiates `llvm::Registry<clang::clangd::Tweak>`.
- `Tweak::Selection::Selection` captures code, cursor, range, AST selection, index, and optional filesystem.
- `prepareTweaks` filters and prepares all registered/module-provided tweaks, then sorts by ID.
- `prepareTweak` locates one tweak by ID and runs `prepare`.
- `Tweak::Effect::fileEdit` and `mainFileEdit` convert `tooling::Replacements` into clangd `Edit`/`FileEdits`.

## Control flow
The registry is validated in debug builds for unique names matching `id()`. `getAllTweaks` instantiates registry entries and lets feature modules contribute extra tweaks. Preparation iterates all tweak instances, applies the caller filter, calls `prepare`, stores successful instances, and sorts them deterministically. Edit helpers create `Edit` objects from source buffers and resolve canonical file paths from `FileID`s.

## Dependencies
Depends on `Tweak.h`, `FeatureModule`, clangd source/path/index helpers, LLVM registry/string utilities, and Clang source manager replacement machinery.

## Integration points
This file is central to code action discovery and execution. Feature modules extend the same tweak list. All tweak implementations rely on `Effect::mainFileEdit`/`fileEdit` to return edits to the server layer.

## Risks
All registered tweaks are instantiated on prepare paths, so constructors and `prepare` methods must stay cheap. `fileEdit` assumes a file entry can be resolved; failure produces an error and can block a tweak result. Debug registry validation catches duplicate IDs only with assertions enabled.

## Test/build signals
Tests should check deterministic tweak ordering, invalid tweak IDs, failed prepare diagnostics, module-contributed tweaks, and file path resolution failures. Build signal includes successful global constructor registration through the LLVM registry.
