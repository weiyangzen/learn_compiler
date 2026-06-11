# Research: sources/llvm-project/clang/test/DebugInfo/CXX/fdebug-info-for-profiling.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/fdebug-info-for-profiling.cpp`
Purpose: checks `-fdebug-info-for-profiling` adds linkage names in low DI modes and enables discriminator/sample-probe passes in appropriate optimization/profile configurations. Key symbol is `foo()`, plus pass-manager RUN lines. Integration role: profiling-friendly debug enrichment and pipeline changes.
