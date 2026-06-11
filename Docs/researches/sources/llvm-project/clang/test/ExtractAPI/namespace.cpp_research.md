# Research: sources/llvm-project/clang/test/ExtractAPI/namespace.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/namespace.cpp`
Simple namespace membership test. It checks that namespace `Foo` is emitted as `c++.namespace`, class `Bar` gets path `Foo/Bar`, and a `memberOf` relationship points from `c:@N@Foo@S@Bar` to `c:@N@Foo`. Risk: minimal, but it anchors path-component behavior for nested scopes.
