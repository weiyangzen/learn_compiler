# Research: sources/llvm-project/clang/include/clang/AST/SelectorLocationsKind.h

Source group: `group-004774-f7e56e24cdc0`
Grouped report: `Docs/researches/groups/group-004774-f7e56e24cdc0_research.md`

## `sources/llvm-project/clang/include/clang/AST/SelectorLocationsKind.h`
- Purpose: defines how Clang classifies Objective-C selector identifier source locations as standard or non-standard.
- Important symbols:
  - `enum SelectorLocationsKind` with `SelLoc_NonStandard`, `SelLoc_StandardNoSpace`, `SelLoc_StandardWithSpace`.
  - Overloaded `hasStandardSelectorLocs(...)` and `getStandardSelectorLoc(...)` for both call-site args (`Expr *`) and method params (`ParmVarDecl *`).
- Dependencies: `clang/Basic/LLVM.h` for `ArrayRef`; forward declarations for `Selector`, `SourceLocation`, `Expr`, `ParmVarDecl`.
- Integration role: source-preserving operations for Objective-C, especially formatting, pretty-printing, rewriting, or diagnostics that need to know whether selector pieces are where Clang expects them.
- Risks:
  - This header is declaration-only; actual positioning rules live elsewhere.
  - There are two near-identical overload families, so callers need to choose expression-vs-parameter context correctly.
