# Research: sources/llvm-project/llvm/include/llvm/WindowsResource/ResourceScriptToken.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/WindowsResource/ResourceScriptToken.h`
- Purpose: token representation for Windows `.rc` script parsing.
- Important symbols: `RCToken`, `RCToken::Kind`, `intValue`, `isLongInt`, `value`, `kind`, `isBinaryOp`.
- Dependencies/config: token kinds are macro-generated from `ResourceScriptTokenList.h`; token stores a non-owning `StringRef`.
- Integration role: lexical layer feeding resource-script parsing/evaluation.
- Risks: token value lifetime is external; comments explicitly warn backing storage must not be freed/reallocated. Consumers must distinguish textual representation from parsed integer semantics.
- Study notes: `isBinaryOp` suggests later parser stages evaluate expressions, not just declarative syntax.
