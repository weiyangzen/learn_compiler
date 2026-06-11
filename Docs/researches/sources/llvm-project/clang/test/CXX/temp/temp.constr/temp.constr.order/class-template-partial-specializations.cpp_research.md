# Research: sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.order/class-template-partial-specializations.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.order/class-template-partial-specializations.cpp`
- Purpose: ordering/subsumption test for constrained class template partial specializations.
- Key symbols: templates `A`..`I`, concepts `C1`, `C2`, nested template `S::F`, and parameter-mapping-sensitive `I<T,U>`. Integration role is partial ordering under concepts and detection of non-specializing partials; risk/study: identical-looking atomic constraints only subsume if parameter mappings line up.
