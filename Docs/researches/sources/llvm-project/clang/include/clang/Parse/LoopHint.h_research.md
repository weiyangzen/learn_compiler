# Research: sources/llvm-project/clang/include/clang/Parse/LoopHint.h

Source group: `group-004807-2c1428859d87`
Grouped report: `Docs/researches/groups/group-004807-2c1428859d87_research.md`

## `sources/llvm-project/clang/include/clang/Parse/LoopHint.h`

Purpose: defines a lightweight parsed representation of loop optimization pragmas such as `#pragma clang loop` and `#pragma unroll`.

Important symbols:
- `struct LoopHint`
- Fields:
  - `SourceRange Range`: full directive source span.
  - `IdentifierLoc *PragmaNameLoc`: pragma introducer name such as `"loop"` or `"unroll"`.
  - `IdentifierLoc *OptionLoc`: specific hint name such as `"vectorize"` or `"unroll"`.
  - `IdentifierLoc *StateLoc`: optional state token, used when a pragma carries an explicit state.
  - `Expr *ValueExpr`: optional argument expression.

Dependencies:
- `clang/Basic/IdentifierTable.h` for `IdentifierLoc`.
- `clang/Basic/SourceLocation.h` for `SourceRange`.
- Forward declaration of `Expr` avoids pulling full AST headers.

Integration role:
- Acts as parser-to-sema transport for loop hint pragmas.
- Encodes both spelling locations and semantic payload so later stages can diagnose or lower pragmas accurately.

Risks:
- Raw pointers imply non-owning lifetime assumptions; users must ensure backing AST/parser objects outlive `LoopHint`.
- The structure is permissive and relies on external invariants; invalid field combinations are possible if producers misuse it.
- Comments describe semantics informally rather than enforcing them in types.

Study notes:
- This is a data carrier, not validation logic.
- To understand actual pragma handling, inspect parser code that populates `LoopHint` and sema code that interprets combinations of `PragmaNameLoc`, `OptionLoc`, `StateLoc`, and `ValueExpr`.
