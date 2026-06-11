# Research: sources/llvm-project/clang/test/CXX/drs/cwg26xx.cpp

Source group: `group-005094-4df97a408e6c`
Grouped report: `Docs/researches/groups/group-005094-4df97a408e6c_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg26xx.cpp`
Purpose: grouped 2600-series DR coverage for C++20+ features and a few older core rules. Important symbols/config: `using enum` with typedefs (`cwg2621`), bit-field narrowing and `<=>` (`cwg2627`), deleted constrained constructors (`cwg2628`), `switch(double)` validation (`cwg2629`), consteval/default argument sequencing (`cwg2631`), constrained `auto` disallowed in structured bindings (`cwg2635`), Unicode named escapes in identifiers/strings (`cwg2640`), lambda capture shadowing with init-capture (`cwg2644`), structural-type NTTP rejection (`cwg2650`), explicit object parameter default arguments (`cwg2653`), CTAD from string literals into arrays (`cwg2681`), lambdas inside requires (`cwg2672`), and ambiguity between static and explicit-object members (`cwg2692`). Dependencies/integration: parser, constraints, constant evaluation, and Unicode tokenization. Risks/study notes: several diagnostics are future-facing (`since-cxx26`), so wording/behavior is likely to churn.
