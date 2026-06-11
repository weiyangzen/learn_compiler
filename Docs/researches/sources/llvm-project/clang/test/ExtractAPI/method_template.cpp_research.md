# Research: sources/llvm-project/clang/test/ExtractAPI/method_template.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/method_template.cpp`
Checks extraction of a class method template. Important pieces are class symbol `Foo`, member template symbol `Bar` with kind `Method Template`, dependent parameter type `c:t0.0`, `swiftGenerics`, and `memberOf` relationship. Risk: private default access is part of the observable contract here and can regress if access filtering changes.
