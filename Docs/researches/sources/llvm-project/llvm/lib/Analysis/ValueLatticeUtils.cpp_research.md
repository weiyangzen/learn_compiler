# Research: sources/llvm-project/llvm/lib/Analysis/ValueLatticeUtils.cpp

Source group: `group-006261-92631fff874d`
Grouped report: `Docs/researches/groups/group-006261-92631fff874d_research.md`

## `sources/llvm-project/llvm/lib/Analysis/ValueLatticeUtils.cpp`
Purpose: Small policy helpers deciding whether interprocedural value lattice tracking is safe for function arguments, returns, and globals.

Important symbols/configuration:
- `canTrackArgumentsInterprocedurally(Function *F)`: requires local linkage and no address taken.
- `canTrackReturnsInterprocedurally(Function *F)`: requires exact definition and not `naked`.
- `canTrackGlobalVariableInterprocedurally(GlobalVariable *GV)`: requires mutable local global with definitive initializer and only simple non-volatile load/store users of the global’s value type.

Dependencies:
- `GlobalVariable.h`, `Instructions.h`.
- Function/global properties from LLVM IR linkage/attribute APIs.

Integration role:
- Acts as a safety filter for cross-function lattice propagation so higher-level analyses only track entities whose uses are sufficiently closed and well-behaved.

Risks:
- Global-variable eligibility is intentionally narrow; any unsupported user shape disables tracking.
- Type equality checks for load/store operands are strict and may reject otherwise analyzable cases involving casts or aggregates.
- No attempt is made to reason about volatile, address escapes, or indirect uses beyond simple user inspection.

Study notes:
- The checks are syntactic and cheap, not proof-heavy.
- For globals, stores of the global itself are explicitly rejected to avoid self-referential/escape cases.
- This file is mostly about soundness boundaries rather than propagation mechanics.
