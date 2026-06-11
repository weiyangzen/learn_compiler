# Research: sources/llvm-project/llvm/lib/CodeGen/RegAllocFast.cpp

Source group: `group-006299-59fe8ef2eeda`
Grouped report: `Docs/researches/groups/group-006299-59fe8ef2eeda_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocFast.cpp`
- Purpose: fast, per-basic-block register allocator intended for fast/debug-oriented codegen, with explicit spill/reload insertion and local physical-register state tracking.
- Important symbols:
  - Pass registration: `fastRegAlloc`, `RegAllocFast`, `RegAllocFastPass`.
  - Helper `InstrPosIndexes` for intra-block dominance ordering with sparse index reassignment for inserted instructions.
  - Main engine `RegAllocFastImpl` with methods like `allocateBasicBlock`, `allocateInstruction`, `allocVirtReg`, `defineVirtReg`, `useVirtReg`, `spill`, `reload`, `reloadAtBegin`, `calcSpillCost`, `displacePhysReg`.
- Configuration/behavior:
  - CLI flag `rafast-ignore-missing-defs` suppresses a start-block assertion around unexpected reloads.
  - Optional `RegAllocFilterFunc`; optional `ClearVirtRegs`.
  - Operates bottom-up within each block, maintaining `LiveVirtRegs`, `RegUnitStates`, `UsedInInstr`, debug-value maps, and per-vreg spill slots.
  - Handles tied defs, early clobbers, regmasks, bundles, inlineasm_br spill ordering, and debug-value rewriting.
- Dependencies:
  - `MachineFrameInfo`, `MachineInstrBuilder`, `RegisterClassInfo`, target spill/load hooks, debug-value helpers, `MachineRegisterInfo`, target opcode knowledge.
- Integration role:
  - Alternative allocator selectable as `"fast"`; converts virtuals to physicals without global live-interval machinery.
  - New-PM pass wrapper preserves CFG analyses and optionally leaves vregs intact if configured.
- Risks:
  - Block-local algorithm necessarily approximates cross-block liveness via `mayLiveIn`/`mayLiveOut`; quality is lower than interval-based allocators.
  - Heavy mutation of MIR operands and debug info makes correctness sensitive to operand reordering and bundle semantics.
  - Uses heuristic limits (`Limit = 8`, copy-chain length 3, etc.) that cap analysis precision.
- Study notes:
  - Best entry points are `allocateBasicBlock` and `allocateInstruction`.
  - `InstrPosIndexes` exists to avoid full renumbering after inserted spills/reloads; it matters for self-loop liveness heuristics and dangling debug-value survival tests.
