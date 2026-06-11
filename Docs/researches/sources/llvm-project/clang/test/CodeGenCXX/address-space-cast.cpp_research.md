# Research: sources/llvm-project/clang/test/CodeGenCXX/address-space-cast.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/address-space-cast.cpp`
- Purpose: Verifies explicit casts from generic pointers to AMDGCN private address space emit `addrspacecast` in assignments and call arguments.
- Key points: `__private__` is `address_space(5)`; `test_cast` covers casts among `char*`, `void*`, `int*`, stores into private pointers, and calls to `func_pchar`, `func_pvoid`, and `func_pint`; `fn(Derived*)` also checks C++ base-pointer conversion in a private AS context. Study note: this is a direct IR-shape test for address-space-qualified pointer conversions.
