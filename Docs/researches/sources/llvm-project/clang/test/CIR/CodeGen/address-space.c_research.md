# Research: sources/llvm-project/clang/test/CIR/CodeGen/address-space.c

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/address-space.c`
Purpose: baseline C address-space attribute coverage for globals, params, and returns. Symbols/config: `int __attribute__((address_space(N))) *`, global `gvar`, functions `foo`, `bar`, `baz`, `get_gvar`. Deps/integration: CIR type lowering and LLVM pointer address spaces. Risks/study notes: explicit address space 0 is checked to collapse to the default representation.
