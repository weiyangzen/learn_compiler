# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-cxx14.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-cxx14.cpp`
Purpose: MS C++14 additions around variable templates, auto-deduced locals returning unnamed/local types, templated local lambdas, `nullptr` PMD NTTPs, repeated-address NTTPs, and `__unaligned` variable templates. Key symbols are `x<T>`, `FunctionWithLocalType`, `LambdaWithLocalType`, `TemplateFuncionWithLocalLambda`, `WithPMD`, and `Zoo`. Integration role: captures how deduced-return entities expose internal local types in symbol names. Risk: version-dependent numbering of local lambda scopes remains a compatibility hotspot.
