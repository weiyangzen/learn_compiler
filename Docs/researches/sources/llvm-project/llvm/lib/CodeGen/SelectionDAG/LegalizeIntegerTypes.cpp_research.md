# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeIntegerTypes.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeIntegerTypes.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeIntegerTypes.cpp/chunk-bbd8b6f23f11-00001-of-00002_research.md` |
| 2 | 262144-264497 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeIntegerTypes.cpp/chunk-bbd8b6f23f11-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bbd8b6f23f11-00001-of-00002`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeIntegerTypes.cpp`

This chunk implements much of LLVM SelectionDAG integer type legalization: promoting illegal integer types to larger legal types and expanding oversized integers into low/high halves. It is part of `DAGTypeLegalizer` and sits behind target-specific legality decisions from `TargetLowering`.

Important entry points visible here are `PromoteIntegerResult`, `PromoteIntegerOperand`, `ExpandIntegerResult`, and `ExpandIntegerOperand`. Each dispatches on `ISD::*` opcodes and either rewrites the node, replaces side-effect results such as chains/glue/overflow flags, or records promoted/expanded mappings with `SetPromotedInteger` / `SetExpandedInteger`. Unsupported cases deliberately call `report_fatal_error`.

Core dependencies are `LegalizeTypes.h`, `TargetLowering`, `SelectionDAG`, `TargetLibraryInfo`, `StackMaps`, `KnownBits`, `DiagnosticInfoLegalizationFailure`, runtime libcall metadata via `RTLIB`, and DAG memory/atomic node classes such as `LoadSDNode`, `StoreSDNode`, `AtomicSDNode`, masked/vector-predicated load/store nodes, gather/scatter nodes, and vector reduction nodes.

Promotion logic preserves signedness and boolean conventions carefully. Signed operations use `SExtPromotedInteger`; unsigned operations use `ZExtPromotedInteger`; bitwise or “don’t care high bits” operations often use `GetPromotedInteger`. `SExtOrZExtPromotedOperands` chooses sign or zero extension based on target cost and known bits. Boolean masks are normalized through `PromoteTargetBoolean`, and compare result types are routed through `getSetCCResultType`.

The file handles many ABI and lowering-sensitive cases. Floating-point-to-integer and integer-to-floating conversions may become libcalls, with strict-FP variants preserving chains. `FPOWI`/`FLDEXP` promotion avoids blindly widening the exponent because that can violate libcall ABI expectations. Atomics may be promoted directly, converted to compare-swap forms, or expanded to outline/sync libcalls. Stackmaps and patchpoints promote operands conservatively while preserving chain/glue results.

Expansion logic splits integer values into low/high pieces and reconstructs operations over halves. Arithmetic expansion handles add/sub carry forms, overflow-producing ops, multiply, divide/remainder libcalls, fixed-point multiply/divide, saturating arithmetic, shifts, rotates, funnel shifts, carry-less multiply, min/max, compares, loads/stores, atomics, and vector reductions. Endianness is explicit in load/store, `VAARG`, vector bitcasts, and split-vector cases.

Notable implementation patterns:
- Chain-result nodes call `ReplaceValueWith` for old chain users.
- Multi-result nodes often replace secondary results manually before returning the primary legalized value.
- Vector-predicated opcodes preserve mask and EVL operands.
- Big-endian paths frequently require swaps, shifts, or different memory offsets.
- Illegal `llvm.read_register` / `llvm.write_register` integer types emit `DiagnosticInfoLegalizationFailure` and return poison or chain-compatible fallback values.

Risks and sharp edges include many target-hook-dependent branches, incomplete TODO/FIXME areas, and explicit unsupported cases. Visible comments call out missing scalable-vector scalarization, missing VP-aware promoted integer helpers, no `VP_ANY_EXTEND` / `VP_SIGN_EXTEND_INREG`, unusual stack-store/load bitcast fallback, potential undefined shifts in one generic shift expansion path, and unresolved issues for non-constant expanded `STACKMAP` operands at the chunk end.

Study notes: read this file as a matrix of “operation semantics × illegal type action.” The key is not just changing the type, but preserving the original operation’s high-bit meaning, flags, memory chain behavior, boolean representation, and target ABI. The dispatch tables are useful maps of which SelectionDAG opcodes have bespoke legalization rules, while helpers like `PromoteSetCCOperands`, `IntegerExpandSetCCOperands`, `ExpandShiftByConstant`, and fixed-point helpers show the reusable legality-preserving transformations.

### Chunk 2: `chunk-bbd8b6f23f11-00002-of-00002`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeIntegerTypes.cpp`

This chunk implements integer operand legalization for stackmap/patchpoint-style SelectionDAG nodes by rewriting oversized constant operands into explicit stackmap constant operand pairs.

**Purpose**
- Handles expansion of integer operands when the operand is a `ConstantSDNode`.
- Converts a constant operand into two operands:
  - `StackMaps::ConstantOp` as a target constant tag of type `MVT::i64`
  - the actual constant value as a target constant using the original operand type `Ty`
- Rebuilds the original DAG node with the modified operand list and replaces all original results.

**Important Symbols**
- `DAGTypeLegalizer::ExpandIntOp_PATCHPOINT(SDNode *N, unsigned OpNo)`
  - Legalizes an integer operand of a `PATCHPOINT` node.
  - Requires `OpNo >= 7`, implying operands before index 7 have fixed patchpoint metadata semantics.
- The preceding visible function has identical structure and likely serves a related stackmap node path, but its function name is not visible in this chunk.
- `ConstantSDNode *CN = dyn_cast<ConstantSDNode>(Op)`
  - Only constant operands are supported.
- `CN->getConstantIntValue()->getValue().getActiveBits() < 64`
  - Rejects constants requiring 64 or more active bits.
- `DAG.getTargetConstant(...)`
  - Produces target-specific constants for the rebuilt node.
- `ReplaceValueWith(...)`
  - Replaces every result value of the old node with the corresponding result of the rebuilt node.

**Dependencies**
- SelectionDAG infrastructure:
  - `SDNode`
  - `SDValue`
  - `SDLoc`
  - `EVT`
  - `MVT::i64`
  - `DAG.getNode`
  - `DAG.getTargetConstant`
- LLVM casting/support utilities:
  - `dyn_cast`
  - `SmallVector`
- Stack map encoding constants:
  - `StackMaps::ConstantOp`

**Integration Role**
- This is part of SelectionDAG integer type legalization.
- It preserves the original node opcode and value type list while rewriting the operand layout.
- The rebuilt node keeps all operands except the expanded one unchanged, replacing the expanded operand with the stackmap constant descriptor/value pair.
- Returning an empty `SDValue()` after replacement signals that the node was already handled.

**Risks / Limitations**
- Non-constant operands are explicitly unsupported and return `SDValue()` without transforming the node.
- Constants with `getActiveBits() >= 64` are also unsupported.
- The code contains FIXME references for unsupported cases:
  - non-constant operands
  - large constants
- The two visible implementations duplicate the same transformation logic, which increases maintenance risk if stackmap/patchpoint legalization behavior changes.
- `assert(OpNo >= 7)` protects debug builds only; release behavior depends on callers respecting operand layout.

**Study Notes**
- The key pattern is “copy operands before, replace one operand with encoded pair, copy operands after, rebuild node.”
- `StackMaps::ConstantOp` appears to be an ABI-relevant marker for how patchpoint/stackmap operands are encoded downstream.
- The legality threshold is based on active bits, not source type width.
- The function does not mutate the existing node directly; it creates a new node and redirects all uses.
