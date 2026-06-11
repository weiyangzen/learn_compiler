# Research: sources/llvm-project/llvm/lib/CodeGen/MIRPrinter.cpp

Source group: `group-006287-6d672c74e40d`
Grouped report: `Docs/researches/groups/group-006287-6d672c74e40d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIRPrinter.cpp`
Implements MIR serialization for modules and machine functions. It converts `MachineFunction` state into YAML plus textual machine-basic-block bodies, mirroring the parser’s expectations. The file also provides `guessSuccessors` and `MIRFormatter::printIRValue`, which are shared formatting utilities for MIR text.

Important symbols/configuration:
- Hidden CL options: `simplify-mir` omits default/unnecessary detail; `mir-debug-loc` controls debug-location printing.
- `MFPrintState` carries `MachineModuleSlotTracker`, register-mask ids, frame-index-to-printable-operand mapping, and sync-scope names.
- Conversion helpers populate YAML sections: MRI/liveins/CSR info, frame info, stack objects, entry-value debug objects, call-site info, constant pool, jump tables, machine metadata nodes, called globals, and prefetch targets.
- `printMBB`, `printMI`, and `printMIOperand` emit the textual MIR body, including instruction flags, operands, bundles, optional symbols/metadata, and `::` memory operands.
- `printStackObjectReference` and `FrameIndexOperand` preserve human-readable `%stack.N.name` / `%fixed-stack.N` spellings consistent with parser expectations.

Dependencies are the machine IR model, YAML mapping layer, slot trackers, target register/instruction info, MIR formatter hooks, and LLVM support/printing utilities. Integration role is the serialization counterpart to `MIRParser.cpp` and `MIParser.cpp`; round-trip fidelity depends on this file matching parser syntax exactly.

Risks/study notes:
- Printer/parser coupling is tight: any new opcode flag, operand kind, metadata spelling, or YAML field must usually be added on both sides.
- `SimplifyMIR` deliberately changes output detail; tests relying on exact MIR structure need to account for that mode.
- Successor printing is heuristic: `guessSuccessors`/`canPredictSuccessors` suppress explicit successor lists when derivable, so control-flow serialization is partly canonicalized rather than purely structural.
- Comments note external tooling coupling too: MI flag spellings must stay synchronized with `llvm/utils/update_mir_test_checks.py`.
