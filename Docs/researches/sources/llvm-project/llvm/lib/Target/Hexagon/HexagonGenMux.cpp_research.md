# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenMux.cpp

Source group: `group-006507-b908386f7cf7`
Grouped report: `Docs/researches/groups/group-006507-b908386f7cf7_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenMux.cpp`
- Purpose: post-RA machine pass that reconstructs a single `mux` from paired conditional transfers when predication failed to subsume them and `.new` predicate proximity is no longer good enough.
- Important configuration: `hexagon-gen-mux-threshold` (`MinPredDist`) controls how far the predicate definition must be from the farther conditional transfer before mux generation is preferred.
- Core algorithm:
  - Work block-local only and require no virtual regs.
  - Track matching true/false conditional transfers to the same destination and predicate.
  - Reject cases where defs/uses between the two transfers would block moving them “up” or “down”.
  - Prefer placing the mux at the later transfer.
- Important symbols:
  - `CondsetInfo` records predicate and true/false instruction indexes.
  - `MuxInfo` stores the chosen replacement site and source operands.
  - `getMuxOpcode` selects among `C2_mux`, `C2_muxir`, `C2_muxri`, `C2_muxii`.
- Dependencies: `HexagonInstrInfo`, `HexagonRegisterInfo`, `LiveRegUnits`, per-block def/use maps over physical regs.
- Integration role: cleanup pass after scheduling/register allocation, complementing earlier conditional-set expansion passes by re-collapsing patterns that stayed as plain conditional moves.
- Risks:
  - Operates within a single basic block only.
  - Kill-flag recomputation is intentionally approximate but safe.
  - Register-pair destinations are excluded.
  - Iterator validity is defended manually because one candidate’s deletion can affect another.
- Study notes: the pass is easiest to read as “detect two half-definitions of one register, check movement legality, then replace with one mux and repair kills.”
