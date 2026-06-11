# Research: sources/llvm-project/clang/test/CodeGen/2002-02-13-UnnamedLocal.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-02-13-UnnamedLocal.c`
Purpose: regression for synthesizing stack slots for aggregates passed without clear source VAR_DECL metadata. Key symbols are `foostruct`, local `xqic`, and call `foo(xqic);`; study note is historical comment explains why generated allocas named `local` existed.
