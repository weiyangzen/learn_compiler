# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonISelDAGToDAGHVX.cpp

Source group: `group-006510-8128fcda2dd3`
Grouped report: `Docs/researches/groups/group-006510-8128fcda2dd3_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonISelDAGToDAGHVX.cpp`

Purpose: HVX-specific DAG-to-DAG instruction selection for Hexagon. The file turns byte-oriented `VECTOR_SHUFFLE`, subvector extracts, rotates, aligns, and several HVX intrinsics into concrete HVX machine nodes, with substantial custom logic for recognizing shuffle networks and composing legal instruction sequences.

Important symbols/configuration:
- `Coloring`, `ForwardDeltaNetwork`, `ReverseDeltaNetwork`, `BenesNetwork`: routing utilities that model delta/reverse-delta/Benes permutation networks and synthesize control bytes for `V6_vdelta`, `V6_vrdelta`, `V6_vshuffvdd`, and `V6_vdealvdd`.
- `OpRef`, `NodeTemplate`, `ResultStack`: mini IR for staging selected machine nodes before materialization; supports direct `SDValue`, backreferences to prior staged results, half extraction, and undef placeholders.
- `ShuffleMask` plus `namespace shuffles`: byte-mask analysis helpers and canonical mask generators for known HVX shuffles (`vpack`, `vshuff`, `vdeal`, `vdealb4w`, `vshuffvdd`, `vdealvdd`).
- `HvxSelector`: central selector object bound to `HexagonDAGToDAGISel`, `SelectionDAG`, `HexagonTargetLowering`, and `HexagonSubtarget`. Key methods are `selectShuffle`, `selectExtractSubvector`, `selectRor`, `selectVAlign`, plus shuffle decomposition helpers `contracting`, `expanding`, `perfect`, `butterfly`, `packs`, `packp`, `vmuxs`, `vmuxp`.
- `HexagonDAGToDAGISel::ppHvxShuffleOfShuffle`: preprocess pass that folds a shuffle-of-shuffles pattern over subvectors of the same HVX pair into one larger shuffle, reducing later selector complexity.
- Gather/dual-output selectors: `SelectV65GatherPred`, `SelectV65Gather`, `SelectHVXDualOutput` map specific Hexagon intrinsics to pseudo/multi-result machine nodes and preserve memory operands.

Dependencies:
- Tightly coupled to Hexagon backend types and opcodes from `HexagonISelDAGToDAG.h`, `HexagonISelLowering.h`, `HexagonSubtarget`, and `Hexagon` opcode/subreg enums.
- Uses `SelectionDAG` APIs extensively: `getMachineNode`, `getTargetExtractSubreg`, `ReplaceNode`, `RemoveDeadNodes`, `getVectorShuffle`, `getBuildVector`.
- Depends on HVX vector length from `HexagonSubtarget::getVectorLength()`; most legality and mask math is parameterized by `HwLen`.
- Uses LLVM ADTs (`SetVector`, `BitVector`, `SmallVector`) and debug machinery for tracing.

Integration role:
- Sits after lowering/legalization but before final machine instruction emission, specializing generic or HexagonISD-marked HVX nodes into actual HVX instructions.
- Complements `HexagonISelLowering.cpp`: lowering there normalizes operations and leaves HVX shuffles/selectable nodes; this file recognizes higher-level shuffle structure and emits efficient hardware-specific sequences.
- Handles recursive/local selection carefully via `select` to avoid selecting shared subgraphs too early; this is important because HVX constant vectors and staged nodes may be created during selection.
- Preprocess hook `PreprocessHvxISelDAG` rewrites DAG patterns before normal selection begins.

Risks:
- Very mask- and index-sensitive code: many paths assume byte vectors, power-of-two lengths, half/pair relationships, or exact subvector boundaries. Off-by-one or wrong-half bugs would miscompile silently.
- `OpRef` uses packed integer flags/backreferences, including negative relative indices via sign extension; this is compact but brittle and hard to audit.
- `select` mutates the DAG while walking dominated subgraphs; correctness depends on careful dead-node cleanup and the `NullifyingVector`/deletion listener machinery.
- Fallback scalarization is correctness-oriented but expensive; if higher-level recognizers miss cases, performance may degrade sharply.
- `std::hash<SDValue>` specialization inside this TU is unusual and backend-local; worth checking for ABI/ODR assumptions if reused elsewhere.
- Gather lowering sets memrefs from intrinsic nodes onto pseudo machine nodes; any mismatch in operand ordering or volatility assumptions affects scheduling/aliasing.

Study notes:
- Read the shuffle pipeline in this order: `selectShuffle` -> `shuffs2`/`shuffp2` -> `contracting`/`packs`/`perfect`/`butterfly` -> `materialize`.
- The file reasons almost entirely in byte masks, even for pair vectors. Understanding `splitMask`, `getInputSegmentList`, `getOutputSegmentMap`, and `packSegmentMask` is key.
- `perfect` is the most algorithmically dense part: it derives transpose/deal/shuffle sequences from bit-column permutations and decomposes them into monotonic swap groups for `vshuffvdd`/`vdealvdd`.
- `butterfly` is the main generic fallback for one-source shuffles; it tries forward delta, reverse delta, then Benes.
- The preprocess `ppHvxShuffleOfShuffle` is important because it exposes larger single shuffles that the selector can optimize better than nested shuffles.
