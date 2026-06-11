# Research: sources/llvm-project/clang/test/Sema/address-constant.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/address-constant.c`
Positive baseline for address constants in initializers. It shows valid uses of object addresses (`&i`, array-to-pointer decay `a`, `&s.i`) and function addresses (`&f`) in file-scope initializers with `expected-no-diagnostics`. Integration role is a regression guard for constant-expression classification of lvalue addresses.
