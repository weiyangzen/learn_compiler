# Research: sources/llvm-project/clang/test/CXX/drs/cwg23xx.cpp

Source group: `group-005094-4df97a408e6c`
Grouped report: `Docs/researches/groups/group-005094-4df97a408e6c_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg23xx.cpp`
Purpose: grouped 2300-series DR coverage spanning inheritance ambiguity, constraints, explicit-object-parameter-era syntax, and constexpr rules. Important symbols/config: `cwg2303` variadic-base ambiguity, `cwg2310` derived-from checks in class bases, `cwg2311` copy elision / init-list materialization, `cwg2352` multi-level cv-qualification references, `cwg2356` constructor viability with inherited/template ctors, `cwg2363` friend enum restrictions, `cwg2369` constrained overload viability, `cwg2376` CTAD placeholders, `cwg2387` extern template on variable templates, and `cwg2390` `__has_cpp_attribute` macro expansion. Dependencies/integration: broad Sema coverage with C++17/20/23 features. Risks/study notes: several comments mark speculative or currently implemented resolutions; this file is a mixed bag of parser, overload, and constraint diagnostics, so regressions can be hard to localize.
