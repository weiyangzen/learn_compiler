# Research: sources/llvm-project/clang/include/clang/AST/StmtIterator.h

Source group: `group-004774-f7e56e24cdc0`
Grouped report: `Docs/researches/groups/group-004774-f7e56e24cdc0_research.md`

## `sources/llvm-project/clang/include/clang/AST/StmtIterator.h`
- Purpose: defines the iterator machinery behind `Stmt::child_iterator`, including special handling for declaration groups and variable-array-type size expressions.
- Core design:
  - `StmtIteratorBase` stores one of three modes in tagged low bits: raw `Stmt **`, declaration-group iteration, or `VariableArrayType` iteration.
  - `StmtIteratorImpl` provides forward-iterator behavior for both mutable and const variants.
- Important symbols:
  - Mode flags `StmtMode`, `SizeOfTypeVAMode`, `DeclGroupMode`.
  - `NextDecl`, `HandleDecl`, `NextVA`, `GetDeclExpr`.
  - Public wrappers `StmtIterator`, `ConstStmtIterator`, `cast_away_const`.
- Dependencies: forward declarations for `Decl`, `Stmt`, `VariableArrayType`; standard iterator headers.
- Integration role: this is the low-level adapter that lets AST nodes expose children uniformly even when the underlying storage is heterogeneous.
- Risks:
  - Tagged-pointer state is compact but non-obvious; bugs here affect every AST traversal.
  - Dereference can synthesize a statement view from a declaration or VLA type rather than simply returning stored `Stmt *`.
  - Equality depends on the raw tagged state, so misuse of mode transitions would be hard to diagnose.
- Study notes: this header explains why many AST node `children()` implementations can hand back `DeclGroupRef`-backed ranges without allocating wrapper arrays.
