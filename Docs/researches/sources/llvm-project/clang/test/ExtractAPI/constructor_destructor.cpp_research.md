# Research: sources/llvm-project/clang/test/ExtractAPI/constructor_destructor.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/constructor_destructor.cpp`
Validates that constructors and destructors are emitted as member symbols under a class, with private default access for class members. Important symbols are `c:@S@Foo`, `c:@S@Foo@F@Foo#`, and `c:@S@Foo@F@~Foo#`, plus `memberOf` relationships and method-kind display names `Constructor`/`Destructor`. Study note: Clang models both with `c++.method` identifiers and a synthetic `void` return in `functionSignature`, which is an API-format choice worth remembering.
