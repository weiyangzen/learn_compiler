# Research: sources/llvm-project/clang/test/SemaCXX/cxx1y-generic-lambdas-variadics.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx1y-generic-lambdas-variadics.cpp`
Purpose: tests generic lambdas with parameter packs, explicit template arguments on `operator()`, nested variadics, and invalid pack expansions. Important symbols: the `explicit_argument_variadics` cases, `PR33082` pack-expansion errors, and `pr42587` malformed uses of packs in trailing return types/default arguments. Dependencies are generic lambda template call syntax, pack expansion rules, delayed template parsing, and block support. Integration role: protects parsing and instantiation logic for variadic generic lambdas, including explicit `operator()<...>` calls that are easy to regress. Study note: several negative tests are about “contains unexpanded parameter pack” diagnostics, which are parser+sema boundary cases.
