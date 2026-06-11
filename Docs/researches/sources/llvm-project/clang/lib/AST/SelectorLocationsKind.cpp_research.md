# Research: sources/llvm-project/clang/lib/AST/SelectorLocationsKind.cpp

Source group: `group-004837-a595f9c8af20`
Grouped report: `Docs/researches/groups/group-004837-a595f9c8af20_research.md`

## `sources/llvm-project/clang/lib/AST/SelectorLocationsKind.cpp`
- Purpose: classifies Objective-C selector source locations as standard or non-standard, and computes canonical selector-piece locations.
- Important symbols:
  - `getStandardSelLoc`: shared offset calculator from an argument location or end location back to the selector token.
  - Templated `getArgLoc` helpers: abstract over `Expr *` and `ParmVarDecl *`.
  - Templated `hasStandardSelLocs`: checks whether provided selector locations match standard no-space or standard-with-space positioning.
  - Public wrappers: `hasStandardSelectorLocs` and `getStandardSelectorLoc` for expressions and parameter declarations.
- Dependencies:
  - Uses `Selector`, `SourceLocation`, `Expr`, and `ParmVarDecl`.
- Integration role:
  - Supports source-location normalization for Objective-C messages/methods, likely for diagnostics, refactoring, and source fidelity checks.
- Risks:
  - Offset arithmetic is token-length based and assumes expected spacing/tokenization; malformed or synthesized locations can produce invalid results.
  - Zero-arg selectors use `EndLoc` backtracking, which is sensitive to missing end locations.
- Study notes:
  - The two exported overload sets differ only in how they derive argument anchor locations.
