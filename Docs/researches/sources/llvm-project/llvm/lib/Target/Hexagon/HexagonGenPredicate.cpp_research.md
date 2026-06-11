# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenPredicate.cpp

Source group: `group-006507-b908386f7cf7`
Grouped report: `Docs/researches/groups/group-006507-b908386f7cf7_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenPredicate.cpp`
- Purpose: machine pass that converts GPR-based boolean logic/comparisons into predicate-register forms when values originated from predicate copies.
- Main state:
  - `PredGPRs`: GPR virtual regs known to carry predicate values.
  - `PUsers`: instructions using those GPRs that may be rewritten.
  - `G2P`: cache mapping GPR carriers back to predicate regs.
- Important symbols/logic:
  - `collectPredicateGPR` seeds the analysis from `C2_tfrpr` and predicate `COPY`.
  - `getPredForm` maps scalar logical opcodes to predicate equivalents; compare-against-zero gets special handling via `C2_not`/`COPY`.
  - `convertToPredForm` builds a predicate-result instruction, then copies result back into a GPR and RAUWs the old def.
  - `isScalarPred` recursively proves a predicate value is scalar-safe before converting zero-comparisons.
- Dependencies: `HexagonInstrInfo`, `HexagonSubtarget`, `MachineRegisterInfo`, `MachineDominatorTree` pass registration, though the visible implementation does not consult the dominator tree directly.
- Integration role: removes unnecessary predicate<->GPR shuttling and exposes Hexagon predicate ops to later machine optimization/codegen.
- Risks:
  - Conversion only proceeds when every relevant use operand is already recognized as a predicate-carrying GPR.
  - Non-`isub_lo` subregister uses are rejected.
  - `getPredRegFor` may insert extra predicate copies when a producer is convertible but not yet rewritten, so pass ordering matters.
- Study notes: follow `collectPredicateGPR -> processPredicateGPR -> convertToPredForm -> eliminatePredCopies`. The pass is iterative because one conversion can create new predicate-carrying GPRs worth revisiting.
