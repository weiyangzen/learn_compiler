# Research: sources/llvm-project/clang/lib/Frontend/ModuleDependencyCollector.cpp

Source group: `group-004917-d7a2fa3c8cef`
Grouped report: `Docs/researches/groups/group-004917-d7a2fa3c8cef_research.md`

## `sources/llvm-project/clang/lib/Frontend/ModuleDependencyCollector.cpp`
- Purpose: collects module-related file dependencies and mirrors them into a destination tree plus `vfs.yaml` overlay for reproducers or sandboxed rebuilds.
- Important symbols: `ModuleDependencyListener` reads AST input-file lists, `ModuleDependencyPPCallbacks` records preprocessor includes, `ModuleDependencyMMCallbacks` records module-map headers, `copyToRoot` copies files and adds VFS mappings, and `writeFileMap` materializes the overlay.
- Dependencies: `ASTReader`, `Preprocessor`, `ModuleMapCallbacks`, VFS/path utilities, `llvm::FileCollector::PathCanonicalizer`, and `llvm::Support::IOSandbox`.
- Integration role: this bridges semantic/module dependency discovery to an on-disk captured file set that later frontend runs can replay through the generated VFS overlay.
- Risks and study notes: file copying deliberately disables sandboxing for the copy step; case-sensitivity detection is heuristic and defaults toward sensitive behavior on failure; only absolute module-map-added headers are collected from that callback path, and any copy failure sets `HasErrors` for later handling.
