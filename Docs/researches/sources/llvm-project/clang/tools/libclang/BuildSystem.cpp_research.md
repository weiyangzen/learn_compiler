# Research: sources/llvm-project/clang/tools/libclang/BuildSystem.cpp

Source group: `group-006100-ef581fe19a69`
Grouped report: `Docs/researches/groups/group-006100-ef581fe19a69_research.md`

## `sources/llvm-project/clang/tools/libclang/BuildSystem.cpp`
Purpose: C API utilities for build-system-facing libclang features: session timestamps, VFS overlays, module map descriptors, and module cache pruning.

Important symbols/configuration: `clang_getBuildSessionTimestamp`; `CXVirtualFileOverlay` wrappers around `llvm::vfs::YAMLVFSWriter`; validation in `clang_VirtualFileOverlay_addFileMapping` enforces absolute paths and rejects `.`/`..`; `CXModuleMapDescriptorImpl` serializes a simple framework module map; `clang_ModuleCache_prune` forwards to `maybePruneImpl`.

Dependencies/integration: bridges Clang/LLVM internals into the stable `clang-c` API, using wrapping helpers and manual buffer allocation via `safe_malloc`.

Risks/study notes: buffer-producing APIs require caller-managed `clang_free`, so ABI/documentation correctness matters. Module map serialization is minimal and framework-specific; it does not validate semantic correctness beyond null checks.
