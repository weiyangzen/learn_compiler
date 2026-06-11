# Research: sources/llvm-project/clang/lib/Analysis/plugins/SampleAnalyzer/CMakeLists.txt

Source group: `group-004850-8a4d83f79201`
Grouped report: `Docs/researches/groups/group-004850-8a4d83f79201_research.md`

## `sources/llvm-project/clang/lib/Analysis/plugins/SampleAnalyzer/CMakeLists.txt`
Build recipe for the sample analyzer plugin.

Important configuration:
- Defines `SampleAnalyzerPlugin` as a loadable module from `MainCallChecker.cpp`.
- Uses an exported-symbol file and links the same analyzer/frontend/core/AST/analysis libraries as the other examples.

Integration role:
- Produces the plugin artifact used by sample plugin tests.

Risk/study note:
- Standard plugin boilerplate; main sensitivity is symbol export and analyzer ABI.
