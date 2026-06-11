# Research: sources/llvm-project/clang/test/CIR/CodeGen/address-space-conversion.cpp

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/address-space-conversion.cpp`
Purpose: tests CIR and LLVM lowering of address-space casts for pointers, references, `nullptr`, and side-effecting comma expressions. Symbols/config: `pi1_t/pi2_t`, `ri1_t/ri2_t`, `cir.cast address_space`, `addrspacecast`. Deps/integration: target address-space type system and C++ cast semantics. Risks/study notes: side effects (`*b++`) must occur even when the final casted value is null.
