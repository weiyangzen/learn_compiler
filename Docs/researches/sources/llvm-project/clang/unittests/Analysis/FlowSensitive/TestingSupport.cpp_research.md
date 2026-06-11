# Research: sources/llvm-project/clang/unittests/Analysis/FlowSensitive/TestingSupport.cpp

Source group: `group-006112-fc3ffcf1a279`
Grouped report: `Docs/researches/groups/group-006112-fc3ffcf1a279_research.md`

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/TestingSupport.cpp`
- Purpose: implements the shared test harness for building ASTs, binding annotations to statements/lines, and running no-op or custom dataflow analyses.
- Important symbols: `isAnnotationDirectlyAfterStatement`, `buildLineToAnnotationMapping`, `buildStatementToAnnotationMapping`, `checkDataflowWithNoopAnalysis`, `findValueDecl`, `findIndirectFieldDecl`, and `parseFormulas`.
- Dependencies/integration: uses Clang lexer/source-manager APIs to validate `// [[annotation]]` placement, `AdornedCFG`-driven runs through `checkDataflow`, and virtual solver/model configuration through `DataflowAnalysisOptions`.
- Risks/study notes: annotation binding is strict by design: one annotation per statement, unique names, and placement immediately after the statement. Failures surface as `llvm::Error`, which many tests assert with `ASSERT_THAT_ERROR(..., llvm::Succeeded())`.
