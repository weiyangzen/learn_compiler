# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth-type-info-vtable.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-type-info-vtable.cpp`
Tests optional ptrauth discrimination for `std::type_info` vtable pointers, mirroring libc++’s annotation logic. It checks both RTTI object layout and virtual dispatch on `std::type_info*`; risk is feature-flag plumbing between language, library ABI, and CodeGen.
