# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ms-ptr-to-member.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ms-ptr-to-member.cpp`
Covers Microsoft member-pointer inheritance models for data and function members, including single/multiple/virtual inheritance flags and incomplete-class cases that should omit inheritance flags. It is a type-system ABI test centered on `DW_TAG_ptr_to_member_type`; study the size/flag differences between `A`, `C`, `D`, `E`, and the pointer-to-pointer incomplete forms.
