# Research: sources/llvm-project/clang/test/CIR/CodeGen/temp-param-obj-decl.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/temp-param-obj-decl.cpp`
Purpose: covers C++20 non-type template parameters of class type (“template parameter objects”) and their emitted globals/usages. Important symbols are `HasMem`, template globals like `_ZTAXtl6HasMemLi*EEE`, `get_ptr`, `get_x`, `get_m`, and `ptr`; CIR checks assert `linkonce_odr comdat` constant globals, `cir.get_global`, and record copies for returned NTTP objects. Dependencies: `-std=c++20`, `x86_64`, and CIR/LLVM/OGCG. Integration role: it ensures CIR represents template parameter objects as real constant storage with ODR-friendly linkage, matching Itanium mangling expectations. Risk/study note: ABI details matter here; mangled names, return conventions for small aggregates, and comdat/linkage are all part of the contract.
