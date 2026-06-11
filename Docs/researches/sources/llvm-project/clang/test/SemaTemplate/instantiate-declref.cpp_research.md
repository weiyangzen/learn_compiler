# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-declref.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-declref.cpp`
Purpose: covers nested dependent decl refs, enums, typedefs, local unions, pointer-to-member safe-bool conversion, and ODR-use triggering of function template instantiation. Key symbols are `N::Outer::Inner::InnerTemplate::VeryInner`, `N2::Outer2::Inner`, `smart_ptr`, `test1::f`, and `test2::f`; integration is name lookup within instantiated nested classes, with risk in member vs type resolution.
