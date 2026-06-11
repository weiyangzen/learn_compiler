# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/SSAFBuiltinForceLinker.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/SSAFBuiltinForceLinker.h`
- Purpose: declares anchor references that force builtin SSAF formats, extractors, and analyses to stay linked.
- Important symbols: extern/static anchor pairs for JSON format, analysis registry, unsafe-buffer usage, pointer flow, and call graph support.
- Dependencies/integration/risk: classic static-registration retention mechanism; adding new builtins requires updating this header or registrations may disappear under dead-strip/link-time GC.
