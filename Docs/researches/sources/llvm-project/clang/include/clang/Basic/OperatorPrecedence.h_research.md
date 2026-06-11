# Research: sources/llvm-project/clang/include/clang/Basic/OperatorPrecedence.h

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/OperatorPrecedence.h`
- Declares precedence levels for expression parsing and a token-to-precedence query.
- Important symbols:
  - `namespace prec { enum Level { Unknown, Comma, Assignment, ... PointerToMember }; }`
  - `getBinOpPrecedence(tok::TokenKind Kind, bool GreaterThanIsOperator, bool CPlusPlus11)`.
- Dependencies/configuration:
  - Depends on `TokenKinds.h`.
  - `GreaterThanIsOperator` and `CPlusPlus11` parameters indicate precedence can depend on parsing context/language mode.
- Integration role:
  - Parser utility for precedence climbing / expression parsing.
- Risks:
  - Context-sensitive `>` handling matters around templates.
- Study notes:
  - This file is intentionally minimal; actual precedence policy lives in the implementation.
