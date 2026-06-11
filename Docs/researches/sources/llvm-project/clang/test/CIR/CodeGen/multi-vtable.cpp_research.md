# Research: sources/llvm-project/clang/test/CIR/CodeGen/multi-vtable.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/multi-vtable.cpp`
- Purpose: checks multiple-inheritance vtable layout and constructor vptr initialization without RTTI.
- Important symbols/configuration: classes `Mother`, `Father`, `Child`; globals `_ZTV5Child`, `_ZTV6Mother`, `_ZTV6Father`; `Child::Child()` uses `cir.base_class_addr`, `cir.vtable.address_point`, and `cir.vtable.get_vptr`.
- Dependencies/integration: ABI-heavy test for record layout, vtable constant shape, address-point selection, and base-subobject vptr stores; built with `-mconstructor-aliases -fno-rtti`.
- Risks/study notes: multiple inheritance means the secondary base (`Father`) gets its own address point and negative offset entry; this is one of the more binary-layout-sensitive CIR tests in the group.
