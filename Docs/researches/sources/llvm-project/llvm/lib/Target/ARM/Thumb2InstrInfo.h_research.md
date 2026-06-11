# Research: sources/llvm-project/llvm/lib/Target/ARM/Thumb2InstrInfo.h

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb2InstrInfo.h`
Purpose: declaration surface for Thumb2 instruction-info behavior and Thumb2/MVE predicate helper APIs.

Important symbols/configuration:
- Declares overrides for branch-tail replacement, MBB splitting legality, copy/load/store, select optimization, commuting, and scheduling boundaries.
- Exposes `getITInstrPredicate`, VPT predicate helpers, inactive-lane operand lookup, and `recomputeVPTBlockMask`.

Dependencies:
- Extends `ARMBaseInstrInfo`; includes `ThumbRegisterInfo.h`.

Integration role:
- Shared contract for Thumb2 backend code and MVE passes needing instruction-level predicate metadata.

Risks:
- The free-function API here couples clients to operand-layout conventions of TableGen-emitted instructions.

Study notes:
- The header marks an important design split: Thumb scalar predicates use IT helpers, MVE vector predicates use VPT helpers.
