# Research: sources/llvm-project/clang/test/ExtractAPI/typedef_struct_enum.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/typedef_struct_enum.c`
Covers typedefed named struct/enum declarations plus a separate typedef of a forward-declared struct. It asserts that `typedef struct Test {} Test;` and `typedef enum Test2 {...} Test2;` are emitted as structure/enumeration symbols rather than plain aliases, while `TypedefedFoo` remains a `Type Alias` to `c:@S@Foo`. Study note: the test clarifies where Clang collapses typedef+definition into one primary record symbol.
