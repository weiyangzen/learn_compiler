# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/member-function-pointer-crash.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/member-function-pointer-crash.cpp`
Purpose: crash regression for `UncountedLocalVarsChecker` involving pointers produced through pointer-to-member invocation.  
Key symbols/deps: `FillLayersPropertyWrapper::LayersGetter`, `(from.*m_layersGetter)()`, `fromLayer`; risk/study note is correct handling of member-function-pointer syntax while still warning on the resulting uncounted local.
