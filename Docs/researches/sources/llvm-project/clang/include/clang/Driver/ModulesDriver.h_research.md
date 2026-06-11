# Research: sources/llvm-project/clang/include/clang/Driver/ModulesDriver.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/Driver/ModulesDriver.h`
- Purpose: declares driver-managed module build support, including stdlib module manifest parsing and module-dependency-driven compilation rewrites.
- Important symbols: `diagnoseModulesDriverArgs`, `StdModuleManifest` with nested `Module` and optional `LocalArguments`, `readStdModuleManifest`, `buildStdModuleManifestInputs`, and `runModulesDriver`.
- Dependencies/integration: links `Compilation` with manifest-driven module inputs and later dependency scanning; uses LLVM VFS and `Expected`.
- Risks: manifest parsing is external-input sensitive; file paths are normalized relative to the manifest path, so location changes matter.
- Study notes: this is the driver-side hook for stdlib/C++20 module orchestration rather than low-level module scanning.
