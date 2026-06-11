# Research: sources/llvm-project/clang/test/Modules/ASTSignature.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/ASTSignature.c`
Modules/PCH binary test comparing two `MyHeader2.pcm` files built under different contexts to ensure identical AST block hash but different file signature. Symbols `my_int`, `var`; depends on `llvm-bcanalyzer`. Risk/study: guards relocatability and signature-hash coverage.
