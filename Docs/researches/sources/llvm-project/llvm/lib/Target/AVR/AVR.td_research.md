# Research: sources/llvm-project/llvm/lib/Target/AVR/AVR.td

Source group: `group-006491-e1e53427ab0b`
Grouped report: `Docs/researches/groups/group-006491-e1e53427ab0b_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVR.td`
Purpose: top-level TableGen entry point for the AVR target.

Important symbols/configuration: includes device, register, instruction, and calling-convention descriptions. Defines `AVRInstrInfo`, `AVRAsmWriter`, `AVRAsmParser`, parser variant settings (`RegisterPrefix = "$"`, `TokenizingCharacters = "+"`), and the top-level `Target` record `AVR`. `RemapAllTargetPseudoPointerOperands<PTRDISPREGS>` indicates pseudo pointer operands are normalized to the displacement-capable pointer register class.

Dependencies/integration: drives generated instruction selector, asm matcher/printer, register info, and target metadata. It is the root of many generated files referenced elsewhere, such as `AVRGenDAGISel.inc`.

Risks/study notes: parser behavior here directly constrains inline-asm/register spelling. The pseudo-pointer remap is worth tracking when studying `SelectInlineAsmMemoryOperand` and frame-index lowering.
