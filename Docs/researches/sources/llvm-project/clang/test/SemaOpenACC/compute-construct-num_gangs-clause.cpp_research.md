# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-num_gangs-clause.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-num_gangs-clause.cpp`
Purpose: C++ semantic coverage for `num_gangs`, especially implicit/explicit/ambiguous conversions and dependent members. Important symbols are `CorrectConvert`, `ExplicitConvertOnly`, `AmbiguousConvert`, `HasInt`, and `TestInst`; diagnostics distinguish invalid non-integral types, required explicit conversions, and multiple integral conversion candidates. Integration role: ensures integer-expression Sema for `num_gangs` follows C++ overload-conversion rules. Risk/study: this file is the clearest source for conversion-policy expectations.
