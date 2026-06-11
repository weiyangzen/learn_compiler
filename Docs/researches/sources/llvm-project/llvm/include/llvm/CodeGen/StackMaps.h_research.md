# Research: sources/llvm-project/llvm/include/llvm/CodeGen/StackMaps.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/StackMaps.h`
- Purpose: stack map and patchpoint/statepoint metadata encoding for runtime services such as GC, deoptimization, and patchable calls.
- Important symbols: operand decoders `StackMapOpers`, `PatchPointOpers`, `StatepointOpers`; serializer/collector `StackMaps`; serialized record pieces `Location`, `LiveOutReg`, `FunctionInfo`, `CallsiteInfo`.
- Dependencies: `MachineInstr`, `AsmPrinter`, MC layer (`MCSymbol`, `MCExpr`, `MCStreamer`), calling conventions, target register info, and debug/printing infrastructure.
- Integration role: records MI-level stackmap/patchpoint/statepoint operands, normalizes them into location/live-out entries, interns constants, then emits the dedicated stack map section for runtime consumers.
- ABI/binary relevance: operand ordering is rigid and explicitly documented in comments. `LocationType`, register numbers, constant-pool indices, live-out encoding, and callsite offsets are part of the emitted binary contract.
- Risks: statepoint parsing is especially positional and mixed-format; `STACKMAP`, `PATCHPOINT`, and `STATEPOINT` use slightly different label-placement and operand conventions. Any target or MI form change must keep these parsers synchronized.
- Study note: read the operand-wrapper classes first; they encode the de facto MI schema that all producers/consumers rely on.
