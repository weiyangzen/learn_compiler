# Research: sources/llvm-project/clang/test/SemaCXX/trivially-relocatable-ptrauth.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/trivially-relocatable-ptrauth.cpp`
Purpose: checks how pointer-authentication qualifiers affect `__builtin_is_cpp_trivially_relocatable`. Important symbols: `NonAddressDiscPtrauth`, `AddressDiscPtrauth`, aggregate/union combinations, and arm64 `-fptrauth-*` run config. Dependencies/integration: ties Clang’s C++26 trivially-relocatable builtin to target-specific ptrauth type metadata; address-discriminated pointers make containing types non-relocatable. Risks/study notes: ABI-sensitive and highly target-specific; this is a good example of backend-relevant type properties surfacing in Sema traits.
