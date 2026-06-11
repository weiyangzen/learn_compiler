# Research: sources/llvm-project/llvm/include/llvm/Support/InstructionCost.h

Source group: `group-006234-d5afc15a868e`
Grouped report: `Docs/researches/groups/group-006234-d5afc15a868e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/InstructionCost.h`
Purpose: represents instruction cost values with saturation arithmetic and an explicit validity state.

Important symbols/configuration: `InstructionCost` stores scaled `Value` and `CostState` (`Valid` or `Invalid`). Constructor multiplies external cost units by `CostGranularity = 4`. Arithmetic operators propagate `Invalid` and saturate on overflow using `MathExtras` helpers. Comparisons are lexicographic on `(State, Value)`, making all valid costs sort before invalid ones. `map` applies a function only when valid.

Dependencies/integration: designed for cost models and transformation heuristics; depends on overflow helpers and `raw_ostream` printing defined out of line.

Risks: `getValue()` asserts validity, so callers must not treat invalid as “unknown but usable.” Internal scaling means raw stored `Value` is not user-facing; direct transformations must preserve granularity semantics. Division by `InstructionCost` relies on RHS internal scaled value and does not guard here against zero-cost RHS.

Study notes: the main design choice is distinguishing “very expensive but valid” from “invalid/unrepresentable.” Saturation avoids overflow explosions when aggregating many costs.
