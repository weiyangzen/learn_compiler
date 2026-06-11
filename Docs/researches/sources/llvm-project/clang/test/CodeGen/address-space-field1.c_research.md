# Research: sources/llvm-project/clang/test/CodeGen/address-space-field1.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/address-space-field1.c`
Purpose: ensures struct field access preserves pointee address spaces through loads, GEPs, and stores. Important symbols/config: macros `__addr1/__addr2`, struct `S`, function `test_addrspace`, and detailed FileCheck of `ptr addrspace(1|2)` IR; integration is CodeGen for member access on qualified pointers. Risks/study notes: member access often canonicalizes through default pointers, so this guards against silent address-space loss in GEP formation.
