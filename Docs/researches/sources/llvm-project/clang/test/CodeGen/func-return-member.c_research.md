# Research: sources/llvm-project/clang/test/CodeGen/func-return-member.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/func-return-member.c`
Purpose: validates extraction of nested aggregate members from a returned struct value, including complex members. Symbols are nested structs `frk/faz/fuz`, external `foo`, globals `X/F/C`, and functions `bar`, `bun`, `ban`. Dependencies are ABI return handling for nested structs and `_Complex float` member access. Risk is misaddressing nested return temporaries or mishandling complex subobject extraction.
