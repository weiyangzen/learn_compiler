# Research: sources/llvm-project/clang/include/clang/Sema/CodeCompleteOptions.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/CodeCompleteOptions.h`
- Purpose: compact bitfield configuration for code-completion behavior.
- Important symbols/config: `IncludeMacros`, `IncludeCodePatterns`, `IncludeGlobals`, `IncludeNamespaceLevelDecls`, `IncludeBriefComments`, `LoadExternal`, `IncludeFixIts`, plus defaults in the constructor.
- Dependencies/integration/risk: consumed by `CodeCompleteConsumer`; defaults favor globals/namespace decls and external loading, so callers must opt out explicitly for leaner completion passes.
