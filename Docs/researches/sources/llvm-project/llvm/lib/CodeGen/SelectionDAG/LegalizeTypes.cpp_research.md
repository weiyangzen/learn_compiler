# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeTypes.cpp

Source group: `group-006307-693a126414c5`
Grouped report: `Docs/researches/groups/group-006307-693a126414c5_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeTypes.cpp`
Purpose: core implementation of `SelectionDAG::LegalizeTypes()`. It walks a `SelectionDAG` bottom-up, rewrites illegal result/operand types into legal forms, tracks replacements/promotions/expansions, and preserves graph consistency while nodes mutate or CSE-morph during legalization.

Important symbols/configuration:
- `EnableExpensiveChecks` (`-enable-legalize-types-checking`) gates `PerformExpensiveChecks()`, a deep invariant verifier over all legalization maps.
- `DAGTypeLegalizer::run()` is the main driver. It seeds `Worklist`, uses `NodeId` states (`ReadyToProcess`, `Unanalyzed`, `Processed`, `NewNode`), legalizes results first, then operands, and revisits mutated nodes through `AnalyzeNewNode`.
- Result legalization dispatch is by `getTypeAction(ResultVT)` into `PromoteIntegerResult`, `ExpandIntegerResult`, `SoftenFloatResult`, `ExpandFloatResult`, `ScalarizeVectorResult`, `SplitVectorResult`, `WidenVectorResult`, `SoftPromoteHalfResult`.
- Operand legalization mirrors that with `PromoteIntegerOperand`, `ExpandIntegerOperand`, etc. Operand helpers must either RAUW all results or update operands in place and request reanalysis.
- `ReplaceValueWith()` is the central RAUW path. It updates `ReplacedValues`, listens to DAG mutation via `NodeUpdateListener`, reanalyzes touched nodes, and avoids remap cycles with `RemapId()` path compression.
- Mapping setters/getters (`SetPromotedInteger`, `SetExpandedInteger`, `SetSplitVector`, `SetWidenedVector`, etc.) validate type relationships and register transformed values.

Dependencies:
- Heavy coupling to `SelectionDAG`, `SDNode`/`SDValue`, `TargetLowering`, `EVT/MVT`, `DataLayout`, and DAG mutation helpers like `UpdateNodeOperands`, `ReplaceAllUsesOfValueWith`, `RemoveDeadNodes`.
- Relies on helpers declared in `LegalizeTypes.h` and implemented across `LegalizeIntegerTypes.cpp`, `LegalizeFloatTypes.cpp`, `LegalizeVectorTypes.cpp`, and `LegalizeTypesGeneric.cpp`.

Integration role:
- This is the orchestration layer for type legalization after vector-op legalization and before later DAG lowering stages. It does not define individual transformations; it coordinates them, preserves fast-math flags, updates root tracking, and verifies that the final DAG contains only legal operand/result types.

Risks:
- Correctness depends on strict invariants across many side maps (`PromotedIntegers`, `ExpandedFloats`, `ReplacedValues`, etc.); subtle bugs can create multi-map membership, dangling remaps, or NewNode leaks.
- The code is mutation-heavy and intentionally tolerates node morphing/CSE during analysis, so ordering bugs are easy to introduce.
- Endianness-sensitive paths in expansion/debug-value transfer (`SetExpandedInteger`) can silently mis-handle halves if changed incorrectly.
- `goto`-based control flow in `run()` is deliberate; refactors can easily break the “legalize one illegality, then rescan” discipline.

Study notes:
- Read `run()` together with `AnalyzeNewNode()` and `ReplaceValueWith()`; those three explain almost all state transitions.
- The large comment block in `PerformExpensiveChecks()` is effectively the contract for all legalization helpers.
- The distinction between “replace result mapping” and “in-place operand update + reanalysis” is central to understanding helper behavior.
