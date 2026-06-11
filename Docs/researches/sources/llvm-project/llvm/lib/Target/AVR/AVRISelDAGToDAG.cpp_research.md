# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRISelDAGToDAG.cpp

Source group: `group-006491-e1e53427ab0b`
Grouped report: `Docs/researches/groups/group-006491-e1e53427ab0b_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRISelDAGToDAG.cpp`
Purpose: AVR DAG-to-DAG instruction selector, with custom handling for frame indices, loads/stores, indirect control flow, inline asm memory operands, and multiplication.

Important symbols/configuration: `AVRDAGToDAGISel` overrides `Select`, `trySelect`, `SelectAddr`, `SelectInlineAsmMemoryOperand`, and several custom selectors. `SelectAddr` folds frame-index and small displacement addressing, with a special allowance for larger frame-index offsets. `selectIndexedLoad` and `selectIndexedProgMemLoad` build postinc/predec forms. `select<ISD::LOAD>` recognizes AVR program-memory address spaces and emits `LPM`/`ELPM` pseudos after copying pointers into `R31:R30`. `select<AVRISD::CALL>` and `select<ISD::BRIND>` lower indirect control flow through `Z`, choosing `ICALL/EICALL` and `IJMP`.

Dependencies/integration: consumes address-space helpers from `AVR.h`, subtarget feature bits from `AVRDevices.td`, generated matcher code from `AVRGenDAGISel.inc`, and emits many pseudos expected by `AVRExpandPseudo` and frame lowering. It also manipulates virtual register classes for inline asm to force `PTRDISPREGS`.

Risks/study notes: program-memory support is partial; indexed progmem cases for 16-bit `LPM` and ELPM postincrement are noted but unimplemented. Several paths call `report_fatal_error` for unsupported program-memory situations rather than gracefully falling back. Multiplication selection relies on later cleanup of `R1` and notes that clearing it is done “dirtily” elsewhere, so that state transition is important to trace.
