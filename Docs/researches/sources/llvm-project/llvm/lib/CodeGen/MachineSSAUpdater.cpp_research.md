# Research: sources/llvm-project/llvm/lib/CodeGen/MachineSSAUpdater.cpp

Source group: `group-006293-7b64b423f171`
Grouped report: `Docs/researches/groups/group-006293-7b64b423f171_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineSSAUpdater.cpp`
Purpose: implements machine-level SSA repair/update utilities for rewriting values across unstructured CFG changes, analogous to IR `SSAUpdater`.

Important symbols/configuration:
- `MachineSSAUpdater::Initialize`, `HasValueForBlock`, `AddAvailableValue` manage the per-block available-value map.
- `GetValueAtEndOfBlock`, `GetValueInMiddleOfBlock`, `RewriteUse` are the main client-facing APIs.
- `LookForIdenticalPHI` reuses equivalent existing PHIs instead of inserting duplicates.
- `InsertNewDef` is the helper for creating `PHI`, `COPY`, or `IMPLICIT_DEF` definitions with cloned vreg attrs.
- The `SSAUpdaterTraits<MachineSSAUpdater>` specialization plugs MIR blocks/values/PHIs into generic `SSAUpdaterImpl`.

Dependencies:
- Uses `MachineRegisterInfo`, `MachineInstrBuilder`, target opcodes, and target register-class constraints.
- Delegates placement/search logic to `SSAUpdaterImpl` from `llvm/Transforms/Utils/SSAUpdaterImpl.h`.

Integration role:
- Lets machine passes rewrite register uses after CFG/value transformations while reestablishing SSA form.
- Handles MIR-specific cases: PHI operands are `(reg, mbb)` pairs, values are `Register`, poison/undef is modeled with `IMPLICIT_DEF`, and register-class mismatches may require inserted `COPY`s.

Risks:
- `GetValueInMiddleOfBlock` has the subtle “definition later in the same block” case; that is the main correctness-sensitive path.
- `RewriteUse` may insert copies when class constraints cannot be reconciled; this preserves correctness but can affect code quality.
- Existing-value-only mode returns `$noreg`/empty `Register` instead of materializing defs, so callers must tolerate failure.

Study notes:
- Read `GetValueInMiddleOfBlock` first; it explains why machine SSA repair needs more than “value at block end”.
- The traits specialization is the key bridge to generic SSAUpdater logic; it defines how PHIs, predecessors, poison, and values behave in MIR.
