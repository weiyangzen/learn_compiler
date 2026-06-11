# Research: sources/llvm-project/clang/lib/CodeGen/MCDCState.h

Source group: `group-004891-28b30d03613d`
Grouped report: `Docs/researches/groups/group-004891-28b30d03613d_research.md`

## `sources/llvm-project/clang/lib/CodeGen/MCDCState.h`
Defines per-function MC/DC bookkeeping used by CodeGen/PGO coverage emission.

Important symbols/configuration:
- Namespace aliasing: `clang::CodeGen::MCDC`, with `using namespace llvm::coverage::mcdc`.
- `State` holds `BitmapBits`, `DecisionByStmt`, and `BranchByStmt`.
- `Decision` tracks `BitmapIdx`, condition index pairs (`IndicesTy`), an `ID`, and `MCDCCondBitmapAddr`. Validity is `ID != InvalidID`.
- `Branch` maps a branch statement to a `ConditionID` and its owning decision statement.

Dependencies and integration:
- Uses `Address`, `DenseMap`, `SmallVector`, and coverage IDs from `llvm/ProfileData/Coverage/MCDCTypes.h`.
- Keys all maps by `const Stmt *`, so later codegen passes can recover MC/DC metadata from AST nodes during function emission.

Risks:
- Statement-pointer identity is assumed stable for the lifetime of function codegen.
- `Decision::update` asserts preexisting validity, so callers must initialize IDs first.
- `BitmapBits`/indexing consistency is external to this header and easy to misuse if updates are out of sync.

Study notes:
- This is data-only state; the interesting logic is elsewhere.
- The structure implies two layers of mapping: decision-level bitmap placement and branch-level condition membership.
