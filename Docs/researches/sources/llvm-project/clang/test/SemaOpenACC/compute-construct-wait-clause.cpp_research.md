# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-wait-clause.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-wait-clause.cpp`
Purpose: C++ `wait` coverage for ambiguous and explicit conversions plus template-dependent integer expressions. `Test` exercises bad conversions in plain, `queues:`, and `devnum:` forms; `TestInst<T>` checks dependent constructors, typedefs, static values, and missing members. Integration role: ensures each wait-argument position applies the same integer-expression rules under C++ overload resolution. Risk/study: this file is a compact spec for conversion diagnostics in the custom wait grammar.
