# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonConstExtenders.cpp

Source group: `group-006503-71c03ed920b3`
Grouped report: `Docs/researches/groups/group-006503-71c03ed920b3_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonConstExtenders.cpp`
Purpose: a `MachineFunctionPass` (`hexagon-cext-opt`) that hoists repeated Hexagon constant extenders into synthesized register initializers, then rewrites multiple extended uses to share that register. It targets code-size / instruction-count reduction for repeated large immediates and absolute/offset addressing forms.

Important symbols/configuration:
- `CountThreshold` / `ReplaceLimit`: hidden CLI knobs controlling minimum sharing opportunity and replacement cap.
- `OffsetRange`: normalized range model for admissible value deviations, including alignment/offset class; central to deciding whether one initializer can serve many uses.
- `RangeTree`: AVL-like interval tree over `OffsetRange` candidates, used to greedily choose common initializer points.
- `ExtRoot` vs `ExtValue`: splits “root” identity of an extended operand (symbol/global/CPI/etc.) from its concrete offset; immediates intentionally use root `0` and carry true value in `Offset`.
- `ExtExpr` / `ExtDesc`: capture how the extended value participates in an expression, including address forms like `##V + Rs<<S`, optional defined register `Rd`, and whether downstream uses can absorb constant deltas.
- Replacement helpers: `getRegOffOpcode`, `getDirectRegReplacement`, `replaceInstrExact`, `replaceInstrExpr`, `insertInitializer`.

Dependencies/integration:
- Tied tightly to Hexagon backend metadata in `HexagonInstrInfo`, `HexagonRegisterInfo`, `HexagonSubtarget`.
- Requires/preserves `MachineDominatorTreeWrapperPass`; uses `MachineRegisterInfo` for SSA-use walking and vreg creation.
- Rewrites machine instructions with `BuildMI`, including memory-mode changes (`io/ur` to `rr`) and COPY/REG_SEQUENCE substitutions.

Integration role:
- Runs after machine instructions exist and before final emission, optimizing constant-extended patterns across blocks.
- Handles both dataflow-like defs (`A2_tfrsi`, `combine*`, some abs-set forms) and direct uses in loads/stores/arithmetic.
- Special-cases stack slots and frame indices so frame-index-based addressing remains representable.

Risks:
- `RangeTree::update` never reinitializes `MaxEnd` to `Range.Max` before folding child maxima; after deletions/rotations this can leave stale large endpoints and over-report interval coverage.
- Greedy assignment/placement uses a single dominating definition point per initializer set; profitable but not globally optimal for distant uses.
- The pass skips personality functions entirely, so EH-heavy code misses the optimization.
- Rewrites absolute-set defs by retargeting all uses; correctness depends on every adjusted use having the expected immediate layout.

Study notes:
- The key mental model is “replace many `##root+offset` uses with one computed register plus per-use delta.”
- Read in order: `recordExtender` → `assignInits` → `calculatePlacement` → `insertInitializer` → `replaceInstr`.
- Debug printers are extensive and useful for understanding chosen initializers and range grouping.
