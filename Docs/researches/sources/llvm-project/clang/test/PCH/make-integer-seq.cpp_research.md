# Research: sources/llvm-project/clang/test/PCH/make-integer-seq.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/make-integer-seq.cpp`
Purpose: smoke-tests serialization of Clang’s `__make_integer_seq` builtin through PCH, with and without eager template instantiation. Important symbols are `Seq`, its `PackSize`, and the alias `MakeSeq`; `fn1` forces one specialization. Risk is builtin-template AST nodes not round-tripping through PCH.
