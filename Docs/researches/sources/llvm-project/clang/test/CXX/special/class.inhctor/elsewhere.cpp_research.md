# Research: sources/llvm-project/clang/test/CXX/special/class.inhctor/elsewhere.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/special/class.inhctor/elsewhere.cpp`
- Purpose: diagnostics for constructor inheritance rules that live outside `[class.inhctor]` wording proper, mainly `using`-declaration placement and direct-base requirements.
- Key symbols: `using B1::B1` at namespace scope, duplicate `using` in `I1`, dependent bases in templates `B`..`F`, and recursive delegating ctor in `G<T>`. Integration role is name lookup and class-member `using` validation; risk/study: dependent direct-base checks produce delayed template diagnostics.
