# Research: sources/llvm-project/llvm/include/llvm/MC/MCParser/AsmLexer.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCParser/AsmLexer.h`
- Purpose and key symbols: lexer for assembly syntax with token buffering (`CurTok`), source cursor state, error state, and many syntax-mode toggles for MASM/Motorola/HLASM behaviors. Supports peeking, `LexUntilEndOfStatement`, comment callbacks via `AsmCommentConsumer`, and `setBuffer`.
- Integration, risks, study notes: feeds `MCAsmParser` and target/object parser extensions. The mode flags materially change tokenization rules, so parser behavior depends on configuring the lexer before consuming tokens; `setBuffer` requires NUL-terminated input, which is an important contract for embedders.
