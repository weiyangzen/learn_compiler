# Research: sources/llvm-project/llvm/lib/Target/ARM/ThumbRegisterInfo.h

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ThumbRegisterInfo.h`
Purpose: declaration of Thumb register-info behavior, especially Thumb1-specific frame-index handling.

Important symbols/configuration:
- Declares overrides for register-class queries, constant-pool loads, frame-index resolution/elimination, and scavenging-slot placement policy.
- Exposes `rewriteFrameIndex` as an internal helper for Thumb1 lowering paths.

Dependencies:
- Extends `ARMBaseRegisterInfo`.

Integration role:
- Defines the interface used by frame lowering, PEI, and stack-slot resolution code for Thumb targets.

Risks:
- Mostly interface-level; the key design point is that Thumb1 diverges from ARMBase behavior for frame-index handling.

Study notes:
- The header comment accurately captures the implementation split: Thumb2 mostly follows the base class, Thumb1 overrides the difficult pieces.
