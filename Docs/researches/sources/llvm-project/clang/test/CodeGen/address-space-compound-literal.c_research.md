# Research: sources/llvm-project/clang/test/CodeGen/address-space-compound-literal.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/address-space-compound-literal.c`
Purpose: verifies that compound literals of an address-space-qualified typedef become globals in the correct address space. Important symbols/config: typedef `a __attribute__((address_space(1)))`, global `x = &(a){1}`, and a grep for `internal addrspace(1) global i32 1`; integration is C compound-literal lowering plus address-space-aware storage placement. Risks/study notes: typedef-carried address spaces are easy to drop during desugaring.
