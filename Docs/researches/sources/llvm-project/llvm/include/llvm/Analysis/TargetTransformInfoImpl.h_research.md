# Research: sources/llvm-project/llvm/include/llvm/Analysis/TargetTransformInfoImpl.h

Source group: `group-006163-537902d015ad`
Grouped report: `Docs/researches/groups/group-006163-537902d015ad_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/TargetTransformInfoImpl.h`
- **Purpose:** Supplies the default implementation layer for the `TTI` contract: a virtual base (`TargetTransformInfoImplBase`) plus CRTP helper (`TargetTransformInfoImplCRTPBase<T>`) that implements common logic and conservative fallbacks.
- **Important symbols/configuration:** `TargetTransformInfoImplBase` stores `const DataLayout &DL` and defines defaults for nearly every TTI hook. The CRTP layer implements generic `getGEPCost`, `getPointersChainCost`, `getInstructionCost`, speculative-execution cost, and default tail-call support delegation.
- **Dependencies:** Uses `ScalarEvolutionExpressions`, `ValueTracking`, `VectorUtils`, `DataLayout`, GEP type iterators, intrinsic and operator utilities, and pattern-matching.
- **Integration role:** Backend TTI classes inherit from this to override only target-specific hooks. Generic mid-end passes therefore always have some answer, even if target code only partially specializes the interface.
- **Risks:** Defaults are heuristic and often deliberately coarse (`1`, `TCC_Basic`, `false`, `InstructionCost::getInvalid()`). If a target forgets to override critical hooks, optimization quality can degrade badly. Some methods intentionally `llvm_unreachable("Not implemented")`, notably `getInstructionCost`/`getPointersChainCost` in the base and `isUniform` for custom uniformity, so wrong inheritance path or missing override can crash. Comments note at least one likely-dead overload (`const getGEPCost` in base).
- **Study notes:** The CRTP `getInstructionCost()` switch is the most useful map from IR opcode to lower-level TTI hooks. It shows how GEPs, loads/stores, casts, shuffles, selects, compares, and intrinsics are normalized before target-specific costing. This file is where LLVM’s “generic cost model” really starts.
