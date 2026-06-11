# Research: sources/llvm-project/clang/include/clang/Frontend/FrontendPluginRegistry.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Frontend/FrontendPluginRegistry.h`
- Purpose: registry alias for frontend plugins implemented as `PluginASTAction`.
- Important symbols: `using FrontendPluginRegistry = llvm::Registry<PluginASTAction>;` plus an extern template declaration for registry ABI/export handling.
- Integration/risk/study notes: this is the plugin discovery hook used by dynamically loaded frontend plugins. The explicit extern template suggests binary boundary concerns and avoids duplicate instantiations across shared-library builds.
