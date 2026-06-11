# Research: sources/llvm-project/clang/test/ExtractAPI/anonymous_record_no_typedef.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/anonymous_record_no_typedef.c`
ExtractAPI regression suite for anonymous structs/enums/unions without typedef names. It checks symbol graph nodes, `memberOf` relationships, path components, and declaration fragments for globals, embedded anonymous members, global anonymous enums, anonymous union members, and array-of-anonymous-struct cases. Risk area is symbol identity/path generation for unnamed record scopes.
