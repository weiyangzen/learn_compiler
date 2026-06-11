# Research: sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Analyses/UnsafeBufferUsage/UnsafeBufferUsageTest.cpp

Source group: `group-006125-0a09cce09b5c`
Grouped report: `Docs/researches/groups/group-006125-0a09cce09b5c_research.md`

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Analyses/UnsafeBufferUsage/UnsafeBufferUsageTest.cpp`
- Purpose: tests SSAF extractor for identifying unsafe buffer/pointer usages in a contributor’s body or initializer.
- Important symbols: `UnsafeBufferUsageTest`, `UnsafeBufferUsageEntitySummary`, `makeSet`, `getEntitySummary`, `getEntityIdForReturn`.
- Key coverage: subscripting, pointer arithmetic, inc/dec, assignments, multi-level pointers, conditionals/casts/comma/paren expressions, array params, function returns, member access, default args, global/field/ctor/init-list initializers, nested definitions, and explicit non-cases like string literals and address-of-only expressions.
- Dependencies: SSAF unsafe-buffer analysis headers, entity-pointer-level model, extractor registry, AST/tooling helpers.
- Integration role: collects unsafe-buffer facts per entity for later WPA/reachability analyses.
- Risks/study notes: ownership is intentionally “closest contributor”; indirect calls are mostly ignored; pointer-level precision matters (`p` vs `*p` vs `arr` dimensionality), so tests are sensitive to AST normalization rules.
