# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCInstrInfo.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCInstrInfo.cpp`
Implements `TargetInstrInfo` services for ARC: stack-slot recognition, branch analysis/editing, copies, loads/stores to stack slots, immediate materialization, and load/store address-mode metadata queries.

Important behavior:
- `isLoadFromStackSlot` / `isStoreToStackSlot` only recognize plain `LD_rs9` / `ST_rs9` family with frame index and zero offset.
- `analyzeBranch` understands unconditional `BR`, pseudo conditional branches `BRcc_*_p`, indirect `J`, and returns; it can delete dead tail instructions when allowed.
- `insertBranch` emits `BR` or pseudo compare-and-branch; it does not directly choose between short and long final branch sequences.
- `loadImmediate` only supports 12-bit signed immediates; larger materialization is unimplemented.
- `isPostIncrement`, `isPreIncrement`, and `getBaseAndOffsetPosition` decode `TSFlags` from TableGen.

Dependencies:
- Uses generated opcode descriptions from `ARCGenInstrInfo.inc`, condition codes from `ARCInfo.h`, and stack MMOs from `MachineFrameInfo`.
- `ARCOptAddrMode` depends on `getBaseAndOffsetPosition` and increment-mode predicates.

Risks / study notes:
- Branch analysis is intentionally limited; any unfamiliar terminator makes it bail out.
- Immediate-loading support is partial and would block broader reuse outside current ARC patterns.
