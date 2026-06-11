# Research: sources/llvm-project/llvm/lib/Target/ARM/ARM.td

Source group: `group-006471-1cb104625987`
Grouped report: `Docs/researches/groups/group-006471-1cb104625987_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARM.td`
Purpose: root TableGen description for the ARM target. It assembles the target’s feature, register, calling convention, scheduling, instruction, processor, assembler parser/writer, and target-definition pieces.

Important symbols/configuration:
- Includes the main ARM `.td` fragments: `ARMFeatures.td`, `ARMArchitectures.td`, `ARMRegisterInfo.td`, `ARMCallingConv.td`, `ARMSchedule*.td`, `ARMInstrInfo.td`, `ARMProcessors.td`.
- `Thumb1OnlyMode : HwMode<[IsThumb1Only]>` and `arm_ptr_rc : RegClassByHwMode<[DefaultMode, Thumb1OnlyMode], [GPR, tGPR]>` define pointer register class remapping by hardware mode.
- `defm : RemapAllTargetPseudoPointerOperands<arm_ptr_rc>;` applies that pointer remap broadly to pseudo instructions.
- `ARMAsmWriter`, `ARMAsmParser`, `ARMAsmParserVariant`, and `ARM : Target` define generated asm printer/parser metadata.
- Parser config includes `ReportMultipleNearMisses = 1` and `PreferSmallerInstructions = true`.

Dependencies:
- Core TableGen interface `llvm/Target/Target.td`.
- Downstream ARM target fragments for features, instructions, schedules, and processor definitions.

Integration role:
- This is the composition root for generated ARM backend artifacts.
- The `Target` definition wires instruction set, assembly writers/parsers, and register-renaming policy into LLVM’s target-generation pipeline.

Risks:
- Include order matters: predicates/schedules/instruction defs are layered intentionally.
- `RegClassByHwMode` and pseudo-pointer remapping are easy places for Thumb1-only regressions if register classes evolve.
- Parser preference for smaller instructions can affect encoding selection and test expectations.

Study notes:
- Read this file as the TableGen entry map, not as the detailed logic source.
- The most important local behavior is hardware-mode-sensitive pointer register-class mapping.
