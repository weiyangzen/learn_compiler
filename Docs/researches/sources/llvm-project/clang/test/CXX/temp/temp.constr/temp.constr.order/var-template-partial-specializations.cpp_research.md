# Research: sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.order/var-template-partial-specializations.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.order/var-template-partial-specializations.cpp`
- Purpose: constrained variable-template partial specialization ordering and non-specializing-definition diagnostics.
- Key symbols: variable templates `a`..`f`, concepts `C1`, `C2`, and nested `S<I>::f`. Integration role is variable-template analogue of constrained class/function ordering; risk/study: partials that do not specialize any argument are rejected even if constraints differ.
