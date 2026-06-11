# Research: sources/llvm-project/clang/test/ExtractAPI/typedef_anonymous_record.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/typedef_anonymous_record.c`
Tests anonymous struct/enum typedefs in both C and C++ header modes. It expects the typedefed anonymous record itself to become the named structure/enumeration symbol (`c:@SA@MyStruct`, `c:@EA@MyEnum`), later typedef chains to reference those symbols, and enum cases to attach via `memberOf`. Study note: this is about symbol ownership/name selection when the source has no tag name.
