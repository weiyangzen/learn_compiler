# Research: sources/llvm-project/llvm/lib/CodeGen/TargetPassConfig.cpp

Source group: `group-006315-9ce411b9558b`
Grouped report: `Docs/researches/groups/group-006315-9ce411b9558b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/TargetPassConfig.cpp`
- Purpose: defines the target-independent codegen pass pipeline and pass-override machinery for the legacy pass manager, including IR prep, instruction selection, register allocation, and post-RA machine passes.
- Important symbols/configuration:
  - Large set of hidden CLI toggles controls or suppresses pipeline stages: e.g. `enable-ipra`, `disable-post-ra`, `fast-isel`, `global-isel`, `verify-machineinstrs`, `start-after`, `stop-before`, `enable-split-machine-functions`, `split-static-data`.
  - `overridePass`/`applyDisable`: map standard pass IDs to disabled/replaced implementations based on CLI.
  - `PassConfigImpl`: stores explicit substitutions and “insert after pass X” requests.
  - `TargetPassConfig::setStartStopPasses` and static `getStartStopInfo`: parse and validate pass slicing options with optional instance numbers.
  - `getCGPassBuilderOption`: exports legacy CLI state into `CGPassBuilderOption`.
  - `registerCodeGenCallback`: hooks new pass instrumentation to disable optional passes based on the same CLI flags.
  - Core pipeline builders: `addIRPasses`, `addPassesToHandleExceptions`, `addISelPrepare`, `addCoreISelPasses`, `addMachinePasses`, `addMachineSSAOptimization`, `addOptimizedRegAlloc`, `addMachineLateOptimization`, `addBlockPlacement`.
- Dependencies:
  - Ties together `TargetMachine`, pass registry/creation APIs, alias analyses, EH lowering, target-specific hooks, MIR profile loading, GlobalISel/SelectionDAG/FastISel, register allocator registry, and many codegen pass IDs.
- Integration role:
  - This is the central scheduler for LLVM backend codegen passes. Targets customize behavior via virtual hooks, pass substitution, inserted passes, and `TargetMachine` options, but the default order lives here.
  - It also mediates between old PM, command-line debugging/testing knobs, and target defaults.
- Risks:
  - Pipeline order is highly coupled. Reordering even “simple” passes can invalidate analyses, break debugify assumptions, or change code quality.
  - Pass slicing (`start-*`/`stop-*`) can produce intentionally partial pipelines; code relying on full-codegen invariants must check `willCompleteCodeGenPipeline()`.
  - GlobalISel fallback/debugify behavior is subtle; `DebugifyIsSafe` is deliberately disabled in some mixed pipelines.
  - Many flags are testing/debug options; accidental exposure in production configs would create hard-to-diagnose backend differences.
- Study notes:
  - Best read as stages: IR cleanup -> exception prep -> ISel choice -> machine SSA optimization -> RA -> post-RA cleanup -> block/layout/emit passes.
  - Distinguish three customization layers: CLI overrides, target pass substitution/insertion, and target virtual hook overrides.
  - `addPass(Pass*)` is the enforcement point for start/stop slicing, machine-pass debugify/verify wrapping, and inserted-pass expansion.
