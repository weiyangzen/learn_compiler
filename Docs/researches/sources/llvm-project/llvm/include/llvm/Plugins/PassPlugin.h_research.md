# Research: sources/llvm-project/llvm/include/llvm/Plugins/PassPlugin.h

Source group: `group-006227-a33395c1e631`
Grouped report: `Docs/researches/groups/group-006227-a33395c1e631_research.md`

## `sources/llvm-project/llvm/include/llvm/Plugins/PassPlugin.h`

- Purpose: defines the stable public interface for new-pass-manager plugins loaded from shared libraries.
- Important symbols/config:
  - `LLVM_PLUGIN_API_VERSION` currently `2`; loader rejects mismatches.
  - `PassPluginLibraryInfo`: `APIVersion`, `PluginName`, `PluginVersion`, `RegisterPassBuilderCallbacks`, `PreCodeGenCallback`.
  - `PassPlugin`: runtime wrapper with `Load`, metadata getters, and callback invokers.
  - Required C entrypoint: `llvmGetPassPluginInfo()`, weakly declared.
- Dependencies: uses `DynamicLibrary`, `Error`, `CodeGenFileType`, `PassBuilder`, `TargetMachine`, and `Module`.
- Integration role: this is the ABI contract between LLVM drivers/tools and third-party pass plugins; pass plugins extend pipelines through `PassBuilder` and optionally intercept pre-codegen.
- Risks:
  - API/ABI stability is version-gated only at the `PassPluginLibraryInfo` shape level; plugin authors must match LLVM’s exact expected struct layout and callback signatures.
  - `PreCodeGenCallback` can short-circuit default backend processing by returning `true`, so plugin behavior can replace normal codegen completely.
- Study notes: plugin authors primarily implement `llvmGetPassPluginInfo` and populate the registration callback; everything else is loader-side convenience.
