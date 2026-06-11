# Research: sources/llvm-project/clang/test/Modules/Reachability-Private.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Reachability-Private.cpp`
Purpose: C++20 module test for private module fragment reachability. Key symbols: exported incomplete `X`, `g`, `factory`, private definition of `X`, inline/static functions. Role: verifies importers cannot use private definitions, and unreached inline definitions are diagnosed. Risks/study notes: expected diagnostics are central; reduced BMI and full BMI must agree.
