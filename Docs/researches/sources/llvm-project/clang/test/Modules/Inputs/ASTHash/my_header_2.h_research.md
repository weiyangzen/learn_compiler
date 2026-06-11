# Research: sources/llvm-project/clang/test/Modules/Inputs/ASTHash/my_header_2.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/ASTHash/my_header_2.h`
Includes `my_header_1.h` and declares `extern my_int var;`; used to build reproducible module ASTs. Role is small but cross-file dependent. Risk/study: declaration/definition split is intentional for hashing tests.
