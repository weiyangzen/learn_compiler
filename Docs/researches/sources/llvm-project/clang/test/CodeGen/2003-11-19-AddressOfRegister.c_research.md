# Research: sources/llvm-project/clang/test/CodeGen/2003-11-19-AddressOfRegister.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-19-AddressOfRegister.c`
Purpose: regression for array/member access off a `register` pointer variable. Key symbol is `register struct item *aa; aa[nt].delta;`; risk is front-end restrictions on register-address-like uses.
