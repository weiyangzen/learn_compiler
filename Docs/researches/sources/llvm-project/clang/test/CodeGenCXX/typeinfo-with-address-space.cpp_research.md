# Research: sources/llvm-project/clang/test/CodeGenCXX/typeinfo-with-address-space.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/typeinfo-with-address-space.cpp`
Purpose: test `std::type_info` API calls (`==`, `!=`, `name`, `before`, `hash_code`) when RTTI objects live in target-specific address spaces. It checks both emitted typeinfo objects (`_ZTI*`, `_ZTS*`, `_ZTV*`) and calls in `Fn(B&)`, including addrspacecasts on AMDGPU/SPIR-V versus normal pointers on x86_64. Integration role is ABI-sensitive RTTI interop; risk is mismatched pointer address spaces at call sites.
