# Research: sources/llvm-project/clang/lib/Analysis/plugins/CMakeLists.txt

Source group: `group-004850-8a4d83f79201`
Grouped report: `Docs/researches/groups/group-004850-8a4d83f79201_research.md`

## `sources/llvm-project/clang/lib/Analysis/plugins/CMakeLists.txt`
Top-level build gate for sample static-analyzer plugins under `clang/lib/Analysis/plugins`.

Important configuration:
- Builds subdirectories only when `CLANG_ENABLE_STATIC_ANALYZER`, `CLANG_PLUGIN_SUPPORT`, and `LLVM_ENABLE_PLUGINS` are all enabled.
- The comment explains the constraint: these plugins rely on unresolved symbols and are only usable on platforms/toolchains supporting Clang plugins.

Integration role:
- Keeps example/test plugins out of unsupported builds.
- Drives the three plugin examples: `SampleAnalyzer`, `CheckerDependencyHandling`, `CheckerOptionHandling`.

Risk/study note:
- If plugin support is off, related tests/examples silently disappear from the build graph.
