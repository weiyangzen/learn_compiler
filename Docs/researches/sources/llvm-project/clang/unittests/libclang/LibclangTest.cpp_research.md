# Research: sources/llvm-project/clang/unittests/libclang/LibclangTest.cpp

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/unittests/libclang/LibclangTest.cpp`
Purpose: broad regression suite for libclang’s C API, covering argument validation, VFS overlays, module cache pruning, index options, preamble storage, skipped ranges, reparsing, serialization, cursor/type queries, rewrite APIs, and file identity behavior.
Important symbols/configuration: `TestVFO` RAII-checks `CXVirtualFileOverlay` serialization; fixture subclasses vary `CXIndexOptions`; `LibclangReparseTest`, `LibclangSerializationTest`, `LibclangRewriteTest`, and `LibclangPrintingPolicyTest` each isolate API families.
Dependencies/integration: heavily exercises `clang-c/Index.h`, `BuildSystem.h`, and `Rewrite.h`, plus LLVM filesystem/path utilities for on-disk state; tests operate through real temporary files and unsaved-file buffers to validate public C API semantics end-to-end.
Risks/study notes: this file is effectively API conformance documentation; many tests depend on filesystem timestamps, module cache cleanup, tokenization after AST reload, and macro/source-location distinctions, so they are valuable when changing libclang’s ABI-facing behavior.
