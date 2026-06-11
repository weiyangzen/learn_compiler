# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-stdinitializerlist-pr12086.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-stdinitializerlist-pr12086.cpp`
Tests nested `std::initializer_list<std::initializer_list<int>>` global initialization for two ABI layouts (`begin+size` and `begin+end`) and for constant versus forced-dynamic initialization. Key symbol is global `nested`; the integration point is initializer_list object layout plus constant-evaluation, with representation mismatches the main risk.
