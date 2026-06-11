# Research: sources/llvm-project/clang/test/CodeGenCXX/temporaries.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/temporaries.cpp`
Very broad suite for temporary materialization, destruction, lifetime extension, reference binding to subobjects/bitfields/array elements, global lifetime-extended temporaries, return elision, conditional lifetime rules, and C++11 vs C++17 differences. Key integration points are `__cxa_atexit`, cleanup blocks, global temp symbols `_ZGR...`, and explicit ctor/dtor call ordering in many namespaces. This is one of the highest-risk files in the set because it couples semantic lifetime rules to IR cleanup structure and ABI-visible global initialization.
