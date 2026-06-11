# Research: sources/llvm-project/llvm/include/llvm/AsmParser/LLToken.h

Source group: `group-006165-620dc1a005f1`
Grouped report: `Docs/researches/groups/group-006165-620dc1a005f1_research.md`

## `sources/llvm-project/llvm/include/llvm/AsmParser/LLToken.h`
- Purpose: master token-kind enum for LLVM IR assembly lexing.
- Important symbols: `lltok::Kind` covers punctuation, keywords, calling conventions, attributes, memory-effect tokens, opcodes, metadata forms, summary-index keywords, and typed/value-carrying token classes like `LabelID`, `GlobalVar`, `Type`, `APFloat`, and `APSInt`.
- Configuration/data generation: attribute tokens are injected from `llvm/IR/Attributes.inc` via macro expansion, so token coverage tracks LLVM attribute definitions automatically.
- Dependencies: consumed by `LLLexer`/`LLParser`; coupled to IR concepts such as attributes, calling conventions, atomics, debug records, and summary-index syntax.
- Integration role: establishes the stable vocabulary between lexer and parser; parser helpers like `parseToken`, fast-math parsing, and instruction dispatch depend on these enum members.
- Risks: this enum is effectively ABI between lexer and parser internals; adding syntax requires coordinated lexer/parser changes, and token-name reuse already shows constraints (`kw_ninf` reused by nofpclass comments, etc.).
- Study notes: the ordering groups are useful: punctuation -> IR/module keywords -> attributes -> opcodes -> metadata -> summary index -> literal/token payload classes.
