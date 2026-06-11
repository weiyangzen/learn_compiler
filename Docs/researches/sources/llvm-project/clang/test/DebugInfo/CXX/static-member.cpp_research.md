# Research: sources/llvm-project/clang/test/DebugInfo/CXX/static-member.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/static-member.cpp`
Broad static-member debug-info test spanning DWARF4/5, MS/non-MS, constexpr/const static members, enums, anonymous namespace types, templates, canonical declaration lines, and `__clang_vtable`-style static member declarations. Important symbols are `C::a/b/c`, constant members, `anon_static_decl_struct`, `static_decl_templ`, `V::const_va`, and namespace `x::y::z`; risk is wrong `DW_TAG_member` vs `DW_TAG_variable`, missing constant values, or using definition lines instead of declaration lines.
