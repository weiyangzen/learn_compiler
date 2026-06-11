# Research: sources/llvm-project/clang/test/ExtractAPI/type-alias.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/type-alias.cpp`
Single C++ `using` alias regression. It checks `using MyAlias = int;` is serialized with kind `c++.typealias`, identifier `c:@MYALIAS`, and expected declaration fragments/title/path. Study note: this complements the C/ObjC `typedef` tests by exercising the C++ alias-declaration path.
