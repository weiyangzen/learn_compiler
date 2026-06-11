# Research: sources/llvm-project/clang/test/ExtractAPI/operator_overload.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/operator_overload.cpp`
Regression for overloaded operator methods. It validates that `int operator+(int x);` is emitted as an instance method with precise ID `c:@S@Foo@F@operator+#I#`, correct parameter and return fragments, and `memberOf` relationship to `Foo`. Study note: operator spelling is treated as the symbol title/path component directly.
