# Research: sources/llvm-project/clang/test/CXX/drs/cwg13xx.cpp

Source group: `group-005093-e257626da25f`
Grouped report: `Docs/researches/groups/group-005093-e257626da25f_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg13xx.cpp`
Purpose: large `-verify` regression file for CWG 1305-1399, exercising Clang semantic diagnostics across dialects from C++98 through `c++2c`. Important symbols are the per-issue namespaces (`cwg1305`, `cwg1310`, `cwg1330`, `cwg1388`, `cwg1391`, etc.), the local `std::initializer_list` and `size_t` shims, and heavy use of `expected-*` annotations keyed by standard version tags. Dependencies are only compiler builtins and the verify harness, but coverage spans `alignof`, constructor-name lookup, template partial specialization ordering, exception-specification instantiation, `auto` deduction, inherited constructors, `constexpr`, union/defaulted ctor rules, variadic pack deduction, and overload resolution. Integration role: semantic conformance suite for `Sema`, especially version-gated diagnostics; risks/study notes: many `FIXME` comments mark intentional divergence or unresolved core-issue behavior, so this file is useful both for current behavior and for identifying areas where future standard or Clang changes will require expected-diagnostic churn.
