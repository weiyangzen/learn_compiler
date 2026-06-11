# Research: sources/llvm-project/clang/test/SemaCXX/implicit-virtual-member-functions.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/implicit-virtual-member-functions.cpp`
Purpose: tests implicit virtual destructor generation when suitable `operator delete` is missing or ambiguous, with different behavior pre-C++11 and across Itanium/MS ABIs. Symbols/config: base `A`, derived `B`, `C`, `D`, and ABI-conditioned expectations. Dependencies/integration: ties semantic deletion of implicit destructors to ABI-sensitive virtual destructor rules. Risks/study: the same source is used to pin significantly different diagnostics across standards and ABIs.
