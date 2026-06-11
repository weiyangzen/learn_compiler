# Research: sources/llvm-project/clang/test/Index/get-cursor.c

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/get-cursor.c`
Small C cursor-position regression file covering struct declarations, fields, type references, multi-declarator vars, and anonymous-member access. Key symbols are `_MyS`, `foo`, `x`, `y`, `r_t`, and `reg.field`; the `RUN` lines query exact source coordinates and check `StructDecl`, `FieldDecl`, `TypeRef`, `VarDecl`, and `MemberRefExpr`. Risk/study note: the anonymous struct inside a union is the nontrivial case because member lookup must still map `field` to the promoted declaration.
