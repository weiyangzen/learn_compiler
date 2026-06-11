# Research: sources/llvm-project/clang/test/CodeGen/nrvo-tracking.cpp

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/nrvo-tracking.cpp`
Purpose: large C++20 regression test for NRVO/copy-elision tracking across lambdas, templates, `auto`/`decltype(auto)`, blocks, calling-convention attributes, alignment attributes, and tricky copy/move constructors.  
Important symbols/configuration: `struct X`, macro-generated `l*`, `f*`, `b*` families, `test_alignas` namespace, `PR51862` cases; checks whether return paths end in direct construction, copy construction, or move construction plus lifetime ends.  
Dependencies/integration: depends on Clang’s return-slot tracking, template/lambda instantiation, block lowering, and alignment affecting NRVO eligibility.  
Risks/study notes: highly sensitive to subtle semantic changes; excellent study file for when named local returns still elide copies versus when alignment/reference type forces copy/move.
