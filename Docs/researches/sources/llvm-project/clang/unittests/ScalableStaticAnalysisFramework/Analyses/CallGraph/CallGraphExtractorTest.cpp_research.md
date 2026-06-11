# Research: sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Analyses/CallGraph/CallGraphExtractorTest.cpp

Source group: `group-006125-0a09cce09b5c`
Grouped report: `Docs/researches/groups/group-006125-0a09cce09b5c_research.md`

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Analyses/CallGraph/CallGraphExtractorTest.cpp`
- Purpose: tests SSAF call-graph extraction into TU summaries.
- Important symbols: custom matchers `DefinedAt`, `HasPrettyName`, `HasNoDirectCallees`, `HasNoVirtualCallees`; fixture `CallGraphExtractorTest`; lookup helper `findSummary`.
- Key coverage: direct vs transitive calls, virtual calls, mixed direct/virtual calls, duplicate callees deduped in sets, declarations-only exclusion, method/static method handling, indirect-call omission, ObjC message omission, definition-location capture, and pretty-name capture.
- Dependencies: SSAF `CallGraphSummary`, extractor registry/builder, AST matchers/tooling, LLVM `Expected`, gmock custom matchers.
- Integration role: validates extractor output shape before whole-program analysis consumes it.
- Risks/study notes: virtual dispatch is intentionally imprecise (`Base::virt` only); function-pointer and ObjC message sends currently contribute no callees; pretty-name spelling for templates is explicitly incomplete.
