# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonISelDAGToDAG.cpp

Source group: `group-006509-b1e2ad9f18a9`
Grouped report: `Docs/researches/groups/group-006509-b1e2ad9f18a9_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonISelDAGToDAG.cpp`
- Purpose: Hexagon SelectionDAG-to-machine-instruction selector plus substantial DAG preprocessing and target-specific lowering glue.
- Important symbols/config: hidden flags `isel-rebalance-addr`, `rebalance-only-opt`, `rebalance-only-imbal`, `hexagon-isel-su`; pass name/debug type; many custom selectors including `SelectIndexedLoad/Store`, intrinsic selectors, vector/predicate conversions, `SelectFDiv`, and address-tree rebalancing.
- Core logic: selects Hexagon opcodes for indexed memory ops, circular/bit-reverse/new circular intrinsics, special shifts/multiply-immediate folds, frame-index handling, carry ops, vector alignment, boolean/FP constants, and software sequences for `FDIV`. `PreprocessISelDAG` rewrites DAG patterns to better match Hexagon addressing and predicate idioms, then optionally rebalances address trees with a Huffman-like reconstruction algorithm.
- Dependencies: heavily tied to `HexagonInstrInfo`, `HexagonSubtarget`, `HexagonMachineFunctionInfo`, `HexagonISelLowering`, intrinsic IDs, `SelectionDAG` mutation APIs, and generated matcher code from `HexagonGenDAGISel.inc`.
- Integration role: central target instruction-selection pass from legalized DAG to Hexagon machine nodes; also emits entry `PS_aligna` and later updates its immediate when stack alignment requirements grow.
- Risks: many transformations mutate the DAG aggressively and depend on exact node shapes, one-use assumptions, target memory alignment, and opcode-specific semantics. Address rebalancing is powerful but subtle: it tracks synthetic weights/heights, RAUW state, and target-specific profitability rules, so regressions can be non-obvious.
- Study notes: read in layers: `Select` dispatch, then memory/intrinsic selectors, then preprocessing (`pp*` helpers), then `rebalanceAddressTrees`. The file mixes legality, profitability, and peephole-style canonicalization, so keeping those roles separate helps comprehension.
