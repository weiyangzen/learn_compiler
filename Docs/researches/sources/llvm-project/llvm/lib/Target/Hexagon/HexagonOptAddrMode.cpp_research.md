# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonOptAddrMode.cpp

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonOptAddrMode.cpp`
- Purpose: MIR/RDF-based pass that rewrites address computations into richer Hexagon addressing modes to remove `addi`, global transfers, or `addasl` scaffolding.
- Important symbols/config: knob `hexagon-amode-growth-limit`; dependency on external `RDFFuncBlockLimit`; class state around `DataFlowGraph`, `Liveness`, `ProcessedAddiInsts`, `Deleted`; main helpers `processAddBases`, `processAddUses`, `analyzeUses`, `changeLoad`, `changeStore`, `changeAddAsl`, `isValidOffset`.
- Core mechanics: builds RDF graph and liveness, collects real uses of defs, validates single reaching defs, rewrites `A2_addi` users by folding immediates into load/store offsets, can retarget sibling `addi` instructions to a first base to enable later folding, and can transform `tfrsi`/`addasl`-based global addressing into absolute or base+register-offset forms when all uses support it.
- Dependencies: Hexagon addressing-mode conversion helpers (`changeAddrMode_*`), RDF/liveness framework, dominator tree/frontier, register aliasing, MIR builders.
- Integration role: late backend cleanup that exploits exact post-isel addressing capabilities using dataflow instead of local pattern matching.
- Risks: complexity is high and strongly tied to RDF correctness; it mutates uses and then patches reaching defs locally to avoid rebuilds until the end; many bailouts are conservative around phis, predication, live-ins, HVX offsets, and frame indices.
- Study notes: follow `runOnMachineFunction -> processBlock`; the pass has two distinct transformations: `addi` offset folding and `tfrsi/addasl` absolute-address folding.
