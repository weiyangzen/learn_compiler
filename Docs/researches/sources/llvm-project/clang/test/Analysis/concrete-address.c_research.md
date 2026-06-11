# Research: sources/llvm-project/clang/test/Analysis/concrete-address.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/concrete-address.c`
Covers `optin.core.FixedAddressDereference` on constant non-null addresses such as `1`, `7`, `0x10000`, and derived integer-pointer casts. Functions `f0`-`f9` exercise plain dereferences, field access, array subscripts, path constraints, and a noted missing function-pointer-call warning. Study note: the checker distinguishes infeasible guarded branches from real fixed-address dereferences and treats string literals as safe.
