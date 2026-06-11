# Research: sources/llvm-project/clang/test/ExtractAPI/field_template.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/field_template.cpp`
Checks extraction of a templated static data member inside a class. It expects `Foo` plus a private `Template Property` symbol `Bar` with precise ID `c:@S@Foo@Bar`, template parameter `T` recorded in `swiftGenerics`, and a `memberOf` edge to `Foo`. Study note: the property symbol is not a function template, so this distinguishes field-template handling from method/global template handling.
