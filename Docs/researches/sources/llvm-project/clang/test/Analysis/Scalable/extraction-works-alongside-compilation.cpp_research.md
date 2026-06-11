# Research: sources/llvm-project/clang/test/Analysis/Scalable/extraction-works-alongside-compilation.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Scalable/extraction-works-alongside-compilation.cpp`
Asserts that SSAF extraction does not prematurely clear the AST during codegen. The run lines compare debug-only `codegenaction` output with and without extraction enabled, expecting “Clearing AST” only without extraction. This is a pipeline-integration regression, not a semantic analysis test.
