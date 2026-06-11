# Research: sources/llvm-project/clang/test/Modules/Inputs/PR28812/Textual.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR28812/Textual.h`
Guarded forward decl `VarStreamArray`, definition of `VarStreamArrayIterator` with converting ctor and `HasError{}` field. Role is textual-header duplication regression. Risk/study: inline field initializer and templated ctor are the semantics.
