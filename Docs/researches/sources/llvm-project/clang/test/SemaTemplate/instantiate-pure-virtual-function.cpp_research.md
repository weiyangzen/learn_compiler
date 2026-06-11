# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-pure-virtual-function.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-pure-virtual-function.cpp`
Purpose: checks warnings for instantiating undefined pure/non-pure virtual template members when bodies or vtables require them. Key symbols are `GH74016::B/D`, `call_pure_virtual_function_from_virtual::B/D`, and `non_pure_virtual_function::B/D`; integration is undefined function-template warning machinery tied to virtual dispatch/vtable use.
