# Research: sources/llvm-project/llvm/lib/CodeGen/MachinePassManager.cpp

Source group: `group-006292-606115aa9f21`
Grouped report: `Docs/researches/groups/group-006292-606115aa9f21_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachinePassManager.cpp`
- **Purpose:** Implements new-pass-manager infrastructure for `MachineFunction` passes, including analysis-manager proxies and the adaptor that runs machine passes from the function pipeline.
- **Important symbols/configuration:** Defines `AnalysisKey FunctionAnalysisManagerMachineFunctionProxy::Key`, explicit template instantiations for `AnalysisManager<MachineFunction>`, `PassManager<MachineFunction>`, and inner/outer proxies, plus `FunctionToMachineFunctionPassAdaptor` and `getMachineFunctionPassPreservedAnalyses()`.
- **Invalidation model:** `FunctionAnalysisManagerMachineFunctionProxy::Result::invalidate` always returns `false` because machine passes must not invalidate IR `Function` analyses. The module/function proxies for `MachineFunctionAnalysisManager` are intentionally coarse: unless the proxy itself and all machine-function analyses are preserved, they clear the inner manager entirely.
- **Adaptor flow:** `FunctionToMachineFunctionPassAdaptor::run` skips declarations and `available_externally` functions, obtains `MachineFunction` via `MachineFunctionAnalysis`, runs pass instrumentation callbacks, executes the machine pass on `MF`, and immediately invalidates MF analyses with the pass’s `PreservedAnalyses`.
- **Machine pass manager behavior:** `PassManager<MachineFunction>::run` iterates machine passes, applies the same instrumentation/invalidation pattern, intersects preserved analyses across passes, and then preserves `AllAnalysesOn<MachineFunction>` in the returned set so outer IR pipelines do not treat machine-pass execution as IR mutation.
- **Dependencies/integration:** This file bridges LLVM IR pass managers with codegen-specific analyses from `MachineFunctionAnalysis.h` / `MachineModuleInfo.h` and the generic IR pass-manager framework in `PassManagerImpl.h`.
- **Risks/study notes:** The invalidation policy is conservative rather than precise, so module/function-level changes can flush all cached machine analyses. The design assumes a strict contract that machine passes never mutate LLVM IR; `getMachineFunctionPassPreservedAnalyses()` encodes that convention by preserving all module/function IR analyses.
