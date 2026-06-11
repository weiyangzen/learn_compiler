# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonConstPropagation.cpp

Source group: `group-006503-71c03ed920b3`
Grouped report: `Docs/researches/groups/group-006503-71c03ed920b3_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonConstPropagation.cpp`
Purpose: Hexagon machine-level constant propagation using a Wegman-Zadeck-style sparse executable-edge/dataflow algorithm, followed by CFG and instruction rewriting.

Important symbols/configuration:
- `ConstantProperties`: compact property lattice for zero/nonzero, finite/infinity/NaN, and sign classes.
- `LatticeCell`: value lattice element with `Top`, `Bottom`, explicit constant sets (up to `MaxCellSize = 4`), or property-only mode when exact-value tracking overflows.
- `MachineConstPropagator`: drives edge executability (`EdgeExec`), executable instructions (`InstrExec`), per-vreg cells, PHI handling, branch evaluation, CFG pruning, and rewrite ordering.
- `MachineConstEvaluator`: target-independent evaluator helpers for comparisons, bitwise ops, extensions, extracts, splats, and subregister evaluation.
- `HexagonConstEvaluator`: Hexagon-specific instruction evaluator/rewriter covering `tfr*`, `CONST32/64`, predicate constants, compares, muxes, ext ops, some vector ops, and branch simplification.

Dependencies/integration:
- Depends on machine SSA-ish properties in `MachineRegisterInfo`; uses `MachineBasicBlock`, `MachineInstrBuilder`, `TargetRegisterInfo`, and Hexagon instruction/register metadata.
- Rewriter mutates branches, removes dead edges/PHI inputs, inserts constant defs, and replaces some ops with simpler forms or `A2_nop`.
- Works entirely at machine level, after instruction selection, using actual Hexagon opcodes and register classes.

Integration role:
- Provides both classic constant folding and executable-path pruning.
- Rewrites branches when predicates become known, removes non-executable branch instructions, and updates CFG successor/predecessor/PHI structure.
- Replaces virtual-register defs with explicit constant materializations (`A2_tfrsi`, `A2_tfrpi`, `A2_combineii`, `CONST64`, `PS_true/false`) and canonicalizes some uses (`M2_maci`, `A2_and`, `A2_or`).

Risks:
- `evaluateANDrr` and `evaluateORrr` both initialize `L1` and `L2` from `Inputs.get(R2.Reg)`; that duplicated lookup is suspicious and likely a typo, reducing correctness/precision when `R1 != R2`.
- Precision deliberately degrades once a cell exceeds 4 exact values; some folds become impossible after conversion to property mode.
- Rewriting depends on previously propagated cells for old vregs; this is why traversal is post-order/backward, and accidental deviation from that strategy would be fragile.
- Branch evaluation intentionally bails on many unrecognized forms, so optimization coverage is selective.

Study notes:
- Read as two layers: generic sparse propagation framework, then Hexagon evaluator/rewrite hooks.
- The most important flow is `propagate()` (discover executable code and meet cells) followed by `rewrite()` (materialize constants and prune CFG).
- Property-based reasoning is especially important for predicate and compare folding even when exact values are not unique.
