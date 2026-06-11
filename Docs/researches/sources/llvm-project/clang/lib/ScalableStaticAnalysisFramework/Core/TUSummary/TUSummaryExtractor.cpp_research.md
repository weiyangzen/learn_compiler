# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/TUSummary/TUSummaryExtractor.cpp

Source group: `group-004959-747ae176ad8a`
Grouped report: `Docs/researches/groups/group-004959-747ae176ad8a_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/TUSummary/TUSummaryExtractor.cpp`
- Purpose: helper implementation for extractor subclasses, especially mapping Clang declarations to SSAF entity IDs.
- Important symbols/config: `getLinkageForDecl`, `TUSummaryExtractor::addEntity`, `addEntityForReturn`.
- Dependencies: Clang AST declarations/linkage, `ASTEntityMapping`, entity/linkage model, `TUSummaryBuilder`.
- Integration role: bridges Clang AST linkage semantics to SSAF’s coarser `EntityLinkageType` and centralizes entity-name lookup before insertion into the TU summary.
- Risks: multiple Clang linkage kinds collapse to `Internal`; if finer distinctions matter later, they are lost here. `llvm_unreachable` guards assume exhaustive handling of Clang linkage enums.
- Study notes: return-value entities are treated specially through `getEntityNameForReturn`, implying SSAF models function returns as separately nameable entities.
