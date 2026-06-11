# Research: sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.constr/non-function-templates.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.constr/non-function-templates.cpp`
- Purpose: constrained class/variable/alias/member template instantiation test with satisfaction diagnostics and delayed instantiation.
- Key symbols: constrained `A`, variable templates `SizeDiff`, `SumSizes`, concept `IsBig`, alias `BigPtr`, constrained `S`, nested `AA::B/b/getB`, `B<T>::type`, `C`, `D`, and `DelayedInst::AAA`. Integration role is non-function template constraint checking and when failures are triggered; risk/study: delayed instantiation of constrained members is explicitly guarded.
