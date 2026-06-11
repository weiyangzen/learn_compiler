# Research: sources/llvm-project/llvm/lib/Analysis/UniformityAnalysis.cpp

Source group: `group-006261-92631fff874d`
Grouped report: `Docs/researches/groups/group-006261-92631fff874d_research.md`

## `sources/llvm-project/llvm/lib/Analysis/UniformityAnalysis.cpp`
Purpose: Specializes the generic uniformity framework for SSA IR values/instructions and wires it into LLVM’s analysis/pass infrastructure.

Important symbols/configuration:
- `GenericUniformityAnalysisImpl<SSAContext>` specializations define SSA-specific behavior:
  - `hasDivergentDefs`, `markDefsDivergent`
  - `pushUsers(Value/Instruction)`
  - `printDivergentArgs`
  - `initialize`
  - `usesValueFromCycle`
  - `propagateTemporalDivergence`
  - `isDivergentUse`
  - `isCustomUniform`
- `initialize` seeds uniformity/divergence from `TargetTransformInfo::getValueUniformity`, including `AlwaysUniform`, `NeverUniform`, `Custom`, and `Default`.
- `UniformityInfoAnalysis::run`: new-PM entry; bails out early if target reports no branch divergence.
- `UniformityInfoPrinterPass`: prints computed results.
- `UniformityInfoWrapperPass`: legacy PM wrapper, with required analyses declared via `INITIALIZE_PASS_*`.

Dependencies:
- Generic engine: `GenericUniformityImpl.h`.
- Control/data-flow context: `DominatorTree`, `CycleAnalysis`, `InstIterator`.
- Target semantics: `TargetTransformInfo`, especially `hasBranchDivergence`, `getValueUniformity`, and `isUniform`.

Integration role:
- Converts target-specific divergence rules into a reusable function analysis result (`UniformityInfo`) for later vectorization/GPU-style control-flow reasoning.
- Uses cycle info to model temporal divergence, not just plain SSA def-use divergence.
- Available under both pass managers.

Risks:
- Correctness depends heavily on `TTI`; wrong target hooks will misclassify divergence.
- `pushUsers(const Instruction&)` skips terminators and assumes non-`AlwaysUniform` status, so upstream invariants matter.
- Temporal divergence propagation relies on cycle membership; unusual loop/cycle structure could be subtle.
- Early exit when `hasBranchDivergence` is false means the whole analysis becomes empty, by design.

Study notes:
- Uniform values are tracked by set membership; “never uniform” values are treated as divergent by omission plus worklist seeding.
- Arguments cannot enter the instruction worklist, so their divergence is propagated manually after initialization.
- `Custom` uniformity is optimistic first (`UniformValues.insert`) and later validated through `TTI->isUniform` with per-operand divergence bits.
