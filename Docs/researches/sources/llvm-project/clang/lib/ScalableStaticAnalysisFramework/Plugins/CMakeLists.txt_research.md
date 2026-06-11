# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Plugins/CMakeLists.txt

Source group: `group-004959-747ae176ad8a`
Grouped report: `Docs/researches/groups/group-004959-747ae176ad8a_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Plugins/CMakeLists.txt`
- Purpose: top-level build gate for SSAF plugins.
- Important symbols/config: plugin subtree only enabled when `CLANG_PLUGIN_SUPPORT`, `LLVM_ENABLE_PLUGINS`, and `NOT WIN32`; currently adds `ExamplePlugin`.
- Dependencies: CMake plugin support and non-Windows dynamic loading model.
- Integration role: enforces that plugins are built as dynamically loaded modules sharing the host tool’s LLVM/Clang/SSAF state instead of statically linking duplicate copies.
- Risks: Windows/PE-COFF is intentionally unsupported because unresolved-symbol module loading is required; comments indicate duplicate `llvm::Registry` state is a real failure mode if link strategy is wrong.
- Study notes: the comments are important architecture guidance, not just build trivia; plugin correctness depends on this dynamic-link discipline.
