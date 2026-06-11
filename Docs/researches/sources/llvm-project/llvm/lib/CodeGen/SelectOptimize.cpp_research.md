# Research: sources/llvm-project/llvm/lib/CodeGen/SelectOptimize.cpp

Source group: `group-006303-2693f447c202`
Grouped report: `Docs/researches/groups/group-006303-2693f447c202_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectOptimize.cpp`

Purpose: LLVM CodeGen function pass that rewrites profitable `select`-style IR into explicit control flow. It targets ordinary `select` plus recognized “select-like” idioms such as `or/add/sub` with `zext/sext/shr`-derived condition materialization, and uses profile, loop, and target cost data to decide whether branches beat predication.

Important symbols/configuration:
- `SelectOptimizeImpl`: core implementation used by both new PM (`run`) and legacy PM (`runOnFunction`).
- `SelectLike`: abstraction over `SelectInst` and certain `BinaryOperator` patterns; key methods are `getTrueValue`, `getFalseValue`, and `getOpCostOnBranch`.
- `SelectGroup`: consecutive select-like instructions sharing one condition; grouping is built by `collectSelectGroups`.
- Heuristic entry points:
  - `optimizeSelectsBase` for non-innermost-loop code.
  - `optimizeSelectsInnerLoops` plus `computeLoopCosts`/`checkLoopHeuristics` for innermost loops.
- Tuning flags:
  - `cold-operand-threshold`
  - `cold-operand-max-cost-multiplier`
  - `select-opti-loop-gradient-gain-threshold`
  - `select-opti-loop-cycle-gain-threshold`
  - `select-opti-loop-relative-gain-threshold`
  - `mispredict-default-rate`
  - `disable-loop-level-heuristics`
- Stats counters track analysis volume and conversion reasons, e.g. `NumSelectConvertedHighPred`, `NumSelectConvertedLoop`.

Dependencies:
- Analysis and profile inputs: `LoopInfo`, `BlockFrequencyInfo`, `ProfileSummaryInfo`, `OptimizationRemarkEmitter`.
- Target hooks: `TargetLowering`, `TargetTransformInfo`, `TargetSchedModel`, `TargetSubtargetInfo`, `TargetMachine`.
- IR utilities: `IRBuilder`, `PatternMatch`, `Dominators`/basic block manipulation, branch weight extraction via `ProfDataUtils`.
- Size-optimization gate: `shouldOptimizeForSize` short-circuits the pass.

Integration role:
- Registered as `"select-optimize"` / “Optimize selects”.
- Runs only when target select lowering is supported and `TTI->enableSelectOptimize()` allows it.
- Consumes profile and target latency info to transform IR before instruction selection.
- `convertProfitableSIGroups` performs the rewrite by splitting the original block, freezing the condition, creating true/false sink blocks as needed, moving one-use dependency slices, and replacing each original select with a PHI in `select.end`.

Risks:
- Profitability depends heavily on metadata quality; missing branch weights reduce precision and can suppress cold-operand reasoning.
- Pattern recognition in `collectSelectGroups` is intentionally narrow; unsupported idioms are ignored.
- Sinking is conservative but still delicate: `getExclBackwardsSlice` excludes side effects, phis, terminators, most loads, colder blocks, and multi-use instructions.
- Loop cost model assumes effectively infinite ILP and uses latency-only costs, so real hardware behavior can diverge.
- Transform correctness relies on `freeze` before branching on the original condition to avoid introducing UB from poison/undef-sensitive control flow.

Study notes:
- Read in this order: pass gating in `run`/`runOnFunction` -> grouping in `collectSelectGroups` -> base heuristics -> loop heuristics -> CFG rewrite in `convertProfitableSIGroups`.
- The most LLVM-specific logic is the “select-like” abstraction and the use of branch prediction + mispredict penalty in `getPredictedPathCost` / `getMispredictionCost`.
- The transformation explicitly updates grouped conditions if an earlier converted `i1` select becomes a PHI, avoiding dangling references across groups.
