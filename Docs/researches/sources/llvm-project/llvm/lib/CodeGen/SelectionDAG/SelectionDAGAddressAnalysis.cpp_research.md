# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGAddressAnalysis.cpp

Source group: `group-006309-bbef9c78bb79`
Grouped report: `Docs/researches/groups/group-006309-bbef9c78bb79_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGAddressAnalysis.cpp`

Implements `SelectionDAG`-level address decomposition and simple alias/containment reasoning through `BaseIndexOffset`. Its job is to normalize memory-address expressions from DAG load/store/lifetime nodes into `(base, index, constant offset, signext flag)` so later codegen passes can compare addresses conservatively without full alias analysis.

Important symbols:
- `BaseIndexOffset::equalBaseIndex(...)`: core equivalence check. Requires both sides to have valid bases and offsets, then compares `(base,index,signext)` with special handling for `GlobalAddressSDNode`, `ConstantPoolSDNode`, and `FrameIndexSDNode`. For fixed frame objects it uses `MachineFrameInfo::getObjectOffset` to derive relative offsets across different frame indices.
- `BaseIndexOffset::computeAliasing(...)`: attempts a yes/no alias answer for two DAG memory ops. It first decomposes both pointers via `match`, then uses relative offset and access sizes (`LocationSize`) to prove overlap/non-overlap. It also handles non-overlapping allocas via distinct non-fixed `FrameIndex` bases and rejects aliasing for mismatched base classes (`FI` vs `GV` vs constant-pool) or distinct non-aliased globals.
- `BaseIndexOffset::contains(...)`: containment predicate for one address range inside another, based on `equalBaseIndex` and byte-to-bit conversion.
- `matchLSNode(...)`: parser for load/store addressing expressions. It folds pre-inc/pre-dec addressing, constant `ADD`/`PTRADD`, some `OR` forms that act like adds under masking, and indexed load/store offsets. It also recognizes `base + index + const` patterns and tracks `SIGN_EXTEND` on the index.
- `BaseIndexOffset::match(...)`: entry point for supported nodes; currently `LSBaseSDNode` and `LifetimeSDNode`.
- Debug-only `dump()` / `print(...)`: textual inspection aid.

Dependencies and configuration:
- Relies on `SelectionDAG`, `SelectionDAGNodes`, `ISDOpcodes`, and `TargetLowering::unwrapAddress` for DAG shape inspection.
- Uses `MemoryLocation::LocationSize` to avoid making claims when access sizes are unknown or scalable.
- Uses `MachineFunction` / `MachineFrameInfo` for frame-index reasoning.
- Treats `GlobalAlias` specially: distinct globals can be considered non-aliasing only if neither side is an alias symbol.
- Debug printing is gated by `!defined(NDEBUG) || defined(LLVM_ENABLE_DUMP)`.

Integration role:
- This is a local, conservative helper for SelectionDAG codegen, not a general LLVM IR alias analysis. It bridges target-independent DAG address forms and later backend decisions that benefit from knowing whether two machine-level memory references share a base or provably do not overlap.

Risks and limitations:
- Heavily pattern-based; unsupported DAG shapes silently degrade to “unknown”.
- `matchLSNode` has an explicit TODO noting early bailout around `ADD`+`MUL` loop-address patterns, which may miss equivalent addresses.
- Alias answers depend on fixed-size accesses; scalable or unknown sizes prevent conclusions.
- Global alias handling is intentionally conservative and may miss no-alias opportunities.
- Frame-index reasoning only derives cross-object offsets for fixed objects; non-fixed allocas are treated conservatively except for the “distinct allocas do not overlap” shortcut.

Study notes:
- Read this together with `SelectionDAGAddressAnalysis.h` to see invariants around `Offset` validity and object construction.
- The key mental model is “prove equality of symbolic base/index, then compare constant deltas”.
- The `OR` handling is subtle: it only treats `or x, C` as addition when `x` is known zero in the mask bits of `C`.
- Indexed load/store result-number handling (`LOAD` result 1, `STORE` result 0) matters because the code is matching the updated pointer result, not just the memory op node shape.
