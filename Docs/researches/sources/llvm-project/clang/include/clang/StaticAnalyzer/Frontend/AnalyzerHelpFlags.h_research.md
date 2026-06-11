# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/AnalyzerHelpFlags.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/AnalyzerHelpFlags.h`
- Declares CLI/help printers for analyzer-facing introspection: checker help, enabled checker list, analyzer config list, and checker config list.
- Depends on `CompilerInstance` where checker availability/configuration is context-sensitive.
- Pure frontend utility surface; behavior lives elsewhere.
