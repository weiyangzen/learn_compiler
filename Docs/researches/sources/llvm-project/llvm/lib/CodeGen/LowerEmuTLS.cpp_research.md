# Research: sources/llvm-project/llvm/lib/CodeGen/LowerEmuTLS.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LowerEmuTLS.cpp`
- Purpose: module pass that lowers defined TLS globals into libgcc-style emulated TLS metadata globals `__emutls_v.*` and optionally template globals `__emutls_t.*`.
- Important symbols/configuration: `LowerEmuTLSPass::run`, legacy `LowerEmuTLS::runOnModule`, `addEmuTlsVar`, `copyLinkageVisibility`. Legacy path gates on `TargetMachine::useEmulatedTLS()`.
- Dependencies: `Module`, `GlobalVariable`, `DataLayout`, `TargetPassConfig`, `TargetMachine`, and analysis invalidation of `GlobalsAA`, `ModuleSummaryIndexAnalysis`, `StackSafetyGlobalAnalysis`.
- Integration role: target-specific lowering for backends/runtime models that do not use native TLS access sequences.
- Risks: only defined TLS vars get concrete initializer structures; declarations only get the `__emutls_v.*` symbol shape. Zero-initializer detection suppresses template emission. Linkage/comdat propagation must stay in sync with original globals.
- Study notes: the emitted `__emutls_v.*` layout is explicit in the code: size, alignment, runtime pointer, template pointer.
