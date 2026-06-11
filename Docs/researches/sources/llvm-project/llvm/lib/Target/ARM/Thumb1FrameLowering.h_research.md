# Research: sources/llvm-project/llvm/lib/Target/ARM/Thumb1FrameLowering.h

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb1FrameLowering.h`
Purpose: Thumb1 frame-lowering class declaration.

Important symbols/configuration:
- Declares overrides for prologue/epilogue emission, callee-save spill/restore, call-frame elimination, reserved-call-frame policy, and epilogue suitability.
- Disables shrink wrapping via `enableShrinkWrapping` returning `false`.
- Declares private LR-fixup helpers.

Dependencies:
- Extends `ARMFrameLowering`; depends on machine-function/frame-lowering interfaces.

Integration role:
- Defines Thumb1’s specialized frame-lowering surface used by PEI and related backend passes.

Risks:
- The header documents a key architectural constraint: Thumb1 epilogues may require synthesized POP/ADD/BX sequences instead of direct LR restoration.

Study notes:
- The comments summarize the core ABI problem more clearly than the implementation: no normal Thumb1 POP-to-LR plus post-pop SP adjustment combination.
