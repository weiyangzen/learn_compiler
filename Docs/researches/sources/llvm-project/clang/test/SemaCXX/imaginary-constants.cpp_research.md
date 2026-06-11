# Research: sources/llvm-project/clang/test/SemaCXX/imaginary-constants.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/imaginary-constants.cpp`
Purpose: acceptance test for GNU imaginary literals (`2i`, `2.0if`, etc.) and, in C++14 system-header mode, coexistence with user-defined literal operators for `std::complex`. Symbols/config: `_Complex` globals `val1`-`val6`, then conditional `std::complex` literal operators under `CXX14`. Dependencies/integration: extension support and tokenization/parsing around suffixes. Risks/study: the system-header pragma suppresses conflicts so both built-in imaginary literals and UDL-based meanings can be exercised.
