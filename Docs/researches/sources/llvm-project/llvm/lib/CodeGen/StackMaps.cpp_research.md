# Research: sources/llvm-project/llvm/lib/CodeGen/StackMaps.cpp

Source group: `group-006313-f3f11e27deee`
Grouped report: `Docs/researches/groups/group-006313-f3f11e27deee_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/StackMaps.cpp`
Purpose: parses stackmap/patchpoint/statepoint machine operands and serializes LLVM stack map records into the target object file’s stackmap section.

Important symbols/configuration:
- Hidden option `-stackmap-version`, but constructor hard-fails unless version `3`.
- Operand helper classes: `StackMapOpers`, `PatchPointOpers`, `StatepointOpers`.
- `parseOperand()` recognizes `DirectMemRefOp`, `IndirectMemRefOp`, `ConstantOp`, physical register operands, and `RegLiveOut` masks.
- Large constants are interned into `ConstPool` and recorded as `ConstantIndex`.
- `recordStackMap`, `recordPatchPoint`, `recordStatepoint` all feed `recordStackMapOpers()`.
- Serialization path: `emitStackmapHeader()`, `emitFunctionFrameRecords()`, `emitConstantPoolEntries()`, `emitCallsiteEntries()`, `serializeToStackMapSection()`.

Dependencies:
- `AsmPrinter`, MC layer (`MCStreamer`, `MCExpr`, `MCObjectFileInfo`), `MachineInstr`, `MachineFrameInfo`, `TargetRegisterInfo`.
- Relies on live-out masks already attached to instructions.

Integration role:
- Central ABI/binary-format implementation for emitted stack map metadata.
- Computes per-function frame-size records and per-callsite location/live-out records.

Risks:
- Parsing is operand-layout-sensitive and assertion-heavy; malformed target opcode operand layouts will crash in asserts.
- Dwarf register mapping walks super-registers; targets must provide consistent DWARF mappings.
- Dynamic frame size is encoded as `UINT64_MAX`, so consumers must treat that as sentinel.
- Oversized location/live-out vectors degrade to an “invalid ID” record instead of hard failure.

Study notes:
- The file is the concrete encoding spec implementation; comments around emitted record formats are high value.
- Statepoint parsing is especially subtle because deopt args, gc pointers, gc maps, and allocas are packed into one MI operand stream.
