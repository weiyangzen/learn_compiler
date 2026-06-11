# Research: sources/llvm-project/llvm/lib/CodeGen/MachinePipeliner.cpp

Source group: `group-006293-7b64b423f171`
Grouped report: `Docs/researches/groups/group-006293-7b64b423f171_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachinePipeliner.cpp`
Purpose: implements LLVM’s machine-level software pipeliner pass using Swing Modulo Scheduling (SMS), with optional fallback `WindowScheduler`. It runs on single-block machine loops before register allocation, while MIR is still in SSA.

Important symbols/configuration:
- `MachinePipeliner::runOnMachineFunction`, `scheduleLoop`, `canPipelineLoop`, `swingModuloScheduler`, `runWindowScheduler` are the main pass entry and loop-selection flow.
- Many `cl::opt` flags gate behavior and tuning: `enable-pipeliner`, `pipeliner-max-mii`, `pipeliner-force-ii`, `pipeliner-max-stages`, `pipeliner-register-pressure`, `window-sched`, `pipeliner-max-num-stores`, testing/experimental codegen toggles, etc.
- `SwingSchedulerDAG::schedule` is the core SMS pipeline: build DAG, add loop-carried deps, compute circuits/MII, order nodes, search for a schedule, then expand to kernel/prolog/epilog code.
- `LoopCarriedOrderDepsTracker`, `SUnitWithMemInfo`, `SwingSchedulerDDG`, `SMSchedule`, `ResourceManager`, and `HighRegisterPressureDetector` are the main internal subsystems.

Dependencies:
- Heavy reliance on LLVM CodeGen analyses and target hooks: `AAResults`, `MachineLoopInfo`, `MachineDominatorTree`, `LiveIntervals`, `MachineOptimizationRemarkEmitter`, `TargetInstrInfo`, `TargetRegisterInfo`, DFA packetizer/sched model.
- Target-specific hooks are essential for loop analysis, memory offset extraction, post-increment modeling, resource modeling, and final schedule acceptance/expansion.

Integration role:
- Bridges generic machine scheduling infrastructure (`ScheduleDAGInstrs`, `SUnit`, dependence edges, resource models) with target loop-pipelining hooks.
- Produces a `ModuloSchedule` then expands it through `ModuloScheduleExpander`, `PeelingModuloScheduleExpander`, or MVE-specific expander.
- Emits optimization remarks and statistics for both successes and rejection reasons.

Risks:
- Correctness depends on subtle dependence modeling. Several comments note preserved legacy behavior, validation-only edges, and FIXME areas around anti/output deps, memory deps, physical register handling, and artificial deps.
- Many heuristics can reject schedules for profitability or safety, so behavior is sensitive to target hooks and command-line flags.
- Register-pressure estimation is approximate and stage-sensitive; schedule normalization for non-pipelined instructions can fail on artificial dependencies.
- There is broad complexity in PHI handling, loop-carried memory aliasing, and instruction rewriting (`InstrChanges` / cloned MIs), which are likely maintenance hotspots.

Study notes:
- Read in this order: loop admission (`canPipelineLoop`) -> DAG/schedule pipeline (`SwingSchedulerDAG::schedule`) -> schedule search (`schedulePipeline`) -> code expansion path.
- Pay attention to the split between ordinary DAG edges, loop-carried edges, and validation-only edges in `SwingSchedulerDDG`.
- The most instructive algorithms here are PHI-cycle rejection, loop-carried memory dependence discovery, recurrence/MII computation, node ordering, and schedule finalization/rewrite.
