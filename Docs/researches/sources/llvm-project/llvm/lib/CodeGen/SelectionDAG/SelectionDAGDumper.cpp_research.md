# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGDumper.cpp

Source group: `group-006310-5d171e0147b3`
Grouped report: `Docs/researches/groups/group-006310-5d171e0147b3_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGDumper.cpp`

This file implements SelectionDAG and SDNode textual dumping/inspection utilities. Its purpose is diagnostics: naming opcodes, printing node types/details/operands, traversing DAG structure, and exposing richer debug dumps under debug or dump-enabled builds.

Important symbols and configuration:
- Hidden CLI flags:
  - `dag-dump-verbose`: enables extended dump metadata such as IR order, node id, divergence, attached `SDDbgValue`s, `pcsections`, and `mmra`.
  - `print-sdnode-addrs`: appends raw node addresses to dumps.
- `SDNode::getOperationName(const SelectionDAG *G)`: central opcode-to-string mapper. It handles builtins, machine opcodes via `TargetInstrInfo`, target-specific nodes via `SelectionDAGTargetInfo`/`TargetLowering`, intrinsic names, condition codes, and VP nodes generated from `VPIntrinsics.def`.
- `printMemOperand(...)`: prints `MachineMemOperand` with as much `MachineFunction`/module/frame-info context as available; falls back to a standalone `LLVMContext` when no DAG is provided.
- Structural printers:
  - `print_types`, `print_details`, `printr`, `print`, `printrWithDepth`, `printrFull`
  - debug-only dump entrypoints: `dump`, `dumpr`, `dumprWithDepth`, `dumprFull`, `SelectionDAG::dump`
- `SDDbgValue::print/dump`: prints debug-value attachments including operand kinds (`SDNODE`, `CONST`, `FRAMEIX`, `VREG`), state flags, and variable name.
- Traversal helpers:
  - `shouldPrintInline`: prints leaf/simple nodes inline except entry token and verbose-with-dbg cases.
  - `DumpNodes`, `DumpNodesr`, `VisitedSDNodeSet`: recursive traversal helpers that avoid repeated expansion.

Dependencies and integration role:
- Depends on core DAG structures (`SelectionDAG`, `SelectionDAGNodes`, `SDNodeDbgValue`), target metadata (`TargetInstrInfo`, `TargetRegisterInfo`, `TargetSubtargetInfo`, `SelectionDAGTargetInfo`), IR metadata/debug types, and machine-layer memory operand/constant pool/frame info classes.
- This is purely introspection infrastructure; it does not affect lowering semantics directly, but it is essential for debugging SelectionDAG formation, target nodes, memory flags, and attached debug info.

Risks:
- The giant opcode/name switch must track `ISDOpcodes.h` and related node classes; missing updates degrade diagnostics and can hide new node types behind unknown labels.
- Dump output is diagnostic, not a stable interface; tests or tooling that parse it are vulnerable to format changes.
- Verbose dumping can expose large amounts of target/debug metadata and may become noisy or expensive on large DAGs.
- Some behavior is build-config dependent (`NDEBUG`, `LLVM_ENABLE_DUMP`), so availability differs between debug/release-style builds.

Study notes:
- `print_details` is the high-value function to study because it encodes how LLVM wants node flags, memoperands, constants, addresses, and debug attachments surfaced.
- `getOperationName` shows the naming hierarchy: generic ISD opcode first, then machine opcode/target node fallback through target interfaces.
- The recursive printers deliberately suppress chain-heavy noise and inline trivial leaves, which explains why dump output is readable but not a full raw serialization.
