# Research: sources/llvm-project/llvm/include/llvm/IR/ReplaceConstant.h

Source group: `group-006217-cf55b0af0d9f`
Grouped report: `Docs/researches/groups/group-006217-cf55b0af0d9f_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/ReplaceConstant.h`

Purpose: declaration for converting constant-expression users, and optionally the constants themselves, into instruction form.

Important symbols/configuration:
- Sole API: `convertUsersOfConstantsToInstructions(ArrayRef<Constant *> Consts, Function *RestrictToFunc = nullptr, bool RemoveDeadConstants = true, bool IncludeSelf = false)`.
- `RestrictToFunc` limits rewriting to one function’s scope.
- `RemoveDeadConstants` controls post-pass cleanup of dead constants.
- `IncludeSelf` extends conversion from users to the passed constants themselves.

Dependencies:
- Only forward declarations here: `ArrayRef`, `Constant`, `Function`.

Integration role:
- This utility is important when later passes require instruction form instead of `ConstantExpr`, or when constant expressions need to be legalized before mutation/analysis.

Risks:
- Rewriting constants into instructions can change placement and ownership constraints; the header makes scope restriction explicit because module-wide rewriting is potentially invasive.
- Skipping dead-constant cleanup may leave now-unreachable constant graphs behind.
- This is declaration-only; exact rewrite strategy and edge-case handling are in the implementation.

Study notes:
- The interesting design choice is surgical scope control: per-constant set, optional per-function restriction, optional self-conversion.
- In LLVM, constant-expression elimination is often a preparatory legalization step rather than a standalone optimization.
