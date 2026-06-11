# Research: sources/llvm-project/clang/test/ExtractAPI/nested_namespaces.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/nested_namespaces.cpp`
Covers namespace-in-namespace extraction. It expects two namespace symbols and one `memberOf` edge from `Foo::Bar` to `Foo`, with path components `["Foo"]` and `["Foo","Bar"]`. Study note: this is the namespace analogue of the class-in-namespace test.
