# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonHardwareLoops.cpp

Source group: `group-006509-b1e2ad9f18a9`
Grouped report: `Docs/researches/groups/group-006509-b1e2ad9f18a9_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonHardwareLoops.cpp`
- Purpose: `MachineFunctionPass` that recognizes countable Hexagon machine loops and rewrites them to `loop0/loop1` + `endloop` hardware-loop form, including preheader creation and latch cleanup.
- Important symbols/config: hidden flags `hexagon-hwloop-preheader`, `hwloop-spec-preheader`, and debug-only `hexagon-max-hwloop` / `hexagon-hwloop-phfn`; statistic `NumHWLoops`; core helpers are `findInductionRegister`, `getLoopTripCount`, `computeCount`, `fixupInductionVariable`, and `createPreheaderForLoop`.
- Core logic: scans PHIs in the header for `R.next = R + imm`, analyzes loop-exit compare/branch via `HexagonInstrInfo`, derives a `CountValue` trip count, emits `J2_loop{i,r}` in the preheader, replaces the exit branch with `ENDLOOP{0,1}`, then removes dead compare/bump instructions.
- Dependencies: tightly coupled to `MachineLoopInfo`, `MachineDominatorTree`, `MachineRegisterInfo`, `HexagonInstrInfo`, `HexagonRegisterInfo`, and Hexagon compare/branch analysis APIs (`analyzeBranch`, `analyzeCompare`, `getPredReg`, `isValidOffset`, `isExtendable`).
- Integration role: late machine-level target optimization after loop normalization/strength reduction; it assumes machine CFG structure is analyzable and may synthesize missing preheaders so later passes (including SWP per comments) can work.
- Risks: transformation is highly pattern- and heuristic-driven; underflow/wrap analysis is intentionally crude, compare fixing rewrites immediates/register uses in place, and CFG/PHI/dominator updates in `createPreheaderForLoop` are delicate. Visible code also maps `C2_cmpgeui` to `GEs`, which looks suspicious for an unsigned compare and is worth verifying.
- Study notes: focus first on `convertToHardwareLoop` as the orchestration path, then trace `fixupInductionVariable` and `computeCount`; `CountValue` is just a lightweight reg/immediate wrapper for trip-count materialization.
