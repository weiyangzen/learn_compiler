# Research: sources/llvm-project/llvm/lib/CodeGen/MachineOptimizationRemarkEmitter.cpp

Source group: `group-006292-606115aa9f21`
Grouped report: `Docs/researches/groups/group-006292-606115aa9f21_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineOptimizationRemarkEmitter.cpp`
- **Purpose:** Provides the machine-code analogue of LLVM’s optimization remark emitter so machine passes can emit diagnostics with optional profile hotness.
- **Important symbols/configuration:** `DiagnosticInfoMIROptimization::MachineArgument` captures a `MachineInstr` as formatted text; `MachineOptimizationRemarkEmitter::computeHotness` queries `MachineBlockFrequencyInfo`; `emit` suppresses remarks below `LLVMContext::getDiagnosticsHotnessThreshold()`.
- **Dependencies/integration:** The emitter is packaged both as a legacy `MachineFunctionPass` and as a new-pass-manager analysis result. Both versions optionally depend on `LazyMachineBlockFrequencyInfo` / `MachineBlockFrequencyAnalysis` when hotness has been requested by the context.
- **Invalidation behavior:** `invalidate` is intentionally trivial except when the emitter was constructed with `MBFI`; then it becomes stale if `MachineBlockFrequencyAnalysis` is invalidated. That keeps the analysis cheap while still tracking hotness freshness.
- **Risks:** If no MBFI is available, remarks still emit but carry no hotness and are compared against threshold as `0`. `MachineArgument` uses `MI.print(...SkipDebugLoc=true)`, so diagnostics intentionally omit location text inside the machine-instruction rendering itself.
- **Study notes:** This file is mostly plumbing: it does not define remark kinds, only the machine-specific transport and hotness population that other codegen passes consume.
