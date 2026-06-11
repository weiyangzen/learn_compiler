# Research: sources/llvm-project/clang/test/ExtractAPI/typedef_underscore.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/typedef_underscore.c`
Variant of anonymous/named typedefed struct using an underscored tag `_MyStruct` and public typedef name `MyStruct`. It checks the primary symbol precise ID tracks the tag (`c:@S@_MyStruct`) but navigator/title/path components prefer the public typedef name. Risk: name-selection rules for tagged typedefs are subtle and visible to API consumers.
