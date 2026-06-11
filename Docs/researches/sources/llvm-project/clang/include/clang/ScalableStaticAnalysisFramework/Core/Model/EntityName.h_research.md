# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/EntityName.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/EntityName.h`
- Purpose: globally stable SSAF entity identifier built from a USR, suffix, and build namespace.
- Important symbols: `EntityName`, ctor `(USR, Suffix, Namespace)`, `makeQualified`, tuple-based comparisons.
- Dependencies/integration/risk: identity composition is explicit but opaque to clients; suffix and namespace both participate in ordering/equality, so accidental mismatch in either changes entity identity.
