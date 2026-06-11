# Research: sources/llvm-project/clang/test/CXX/drs/cwg29xx.cpp

Source group: `group-005094-4df97a408e6c`
Grouped report: `Docs/researches/groups/group-005094-4df97a408e6c_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg29xx.cpp`
Purpose: grouped 2900-series DR coverage for modern explicit object parameters, friend declarations, constrained overload address-taking, and constexpr placement new. Important symbols/config: malformed constrained deduction guide syntax (`cwg2913`), `this void` invalidity (`cwg2915`), friend template declaration shape (`cwg2917`), overloaded-function address resolution with constraints (`cwg2918`), constexpr placement new changing storage type in union (`cwg2922`), and `decltype(nullptr)` size/alignment (`cwg2966`). Dependencies/integration: parser/Sema plus future `since-cxx26` constexpr diagnostics. Risks/study notes: `cwg2918` is valuable for studying how constraints affect overload set address formation, not just ordinary calls.
