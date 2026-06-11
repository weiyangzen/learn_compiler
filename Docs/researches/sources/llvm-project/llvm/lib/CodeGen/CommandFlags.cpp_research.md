# Research: sources/llvm-project/llvm/lib/CodeGen/CommandFlags.cpp

Source group: `group-006276-61dee189d845`
Grouped report: `Docs/researches/groups/group-006276-61dee189d845_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/CommandFlags.cpp`
- Purpose: defines shared codegen CLI flags for tools like `llc`/`opt`, exposes typed accessors in `llvm::codegen`, and converts flag state into `TargetOptions`, target CPU/features, and `TargetMachine` creation inputs.
- Important symbols: accessor macros `CGOPT`/`CGLIST`/`CGOPT_EXP`; registrar classes `RegisterCodeGenFlags`, `RegisterMTuneFlag`, `RegisterSaveStatsFlag`; `InitTargetOptionsFromCodeGenFlags`; `setFunctionAttributes`; `createTargetMachineForTriple`; statistics helpers.
- Configuration surface is large: relocation/code model, exception model, file type, FP behavior, sectioning, TLS, debug tuning, vector library, XCOFF/AIX options, integrated assembler, BB sections, machine-function splitting, stack-size/addrsig/callgraph emission, and stats saving.
- Dependencies: LLVM command-line library, host CPU/feature detection, `TargetRegistry`, `SubtargetFeatures`, IR attributes/intrinsics, MC target option flags, filesystem/path helpers for stats output.
- Integration role: this file is the canonical bridge from process-level flags to per-module/per-function backend configuration. `setFunctionAttributes` appends or injects IR function attrs, while `InitTargetOptionsFromCodeGenFlags` fills `TargetOptions` consumed by backend construction.
- Risks: registration is required before any getter call (`assert(NAME##View)`), so tool startup order matters. Some flags have “explicit vs default-from-triple” semantics via `std::optional`, and `basic-block-sections` may silently degrade to `List` mode with an error printed if the function list file cannot be loaded.
- Study notes: “native” CPU handling is split: `getCPUStr`/`getTuneCPUStr` use `sys::getHostCPUName`, while `getFeaturesStr`/`getFeatureList` separately query host features and merge `-mattr`.
