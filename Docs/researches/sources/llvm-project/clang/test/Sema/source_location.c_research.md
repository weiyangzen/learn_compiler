# Research: sources/llvm-project/clang/test/Sema/source_location.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/source_location.c`
Positive test for `__builtin_FILE`, `__builtin_FILE_NAME`, `__builtin_FUNCTION`, `__builtin_FUNCSIG`, `__builtin_LINE`, and `__builtin_COLUMN`. It checks constant-expression usability, interaction with `#line`, empty function-name behavior at file scope, and const-string mode differences. Integration role is source-location builtin lowering and literal typing.
