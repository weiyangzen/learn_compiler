# Research: sources/llvm-project/llvm/include/llvm/Target/TargetMachine.h

Source group: `group-006241-73099d2061d8`
Grouped report: `Docs/researches/groups/group-006241-73099d2061d8_research.md`

## `sources/llvm-project/llvm/include/llvm/Target/TargetMachine.h`
- Purpose: central abstract interface for backend code generation. It owns target identity/state (`TheTarget`, `Triple`, CPU/features, `DataLayout`, MC info, `TargetOptions`) and defines the extensibility points each concrete backend overrides.
- Important symbols: `TargetMachine` constructor captures target triple/CPU/features/options; `getSubtargetImpl`, `getObjFileLowering`, `createMachineFunctionInfo`, scheduler hooks, YAML MI serialization hooks, `getTargetIRAnalysis`, `getTargetTransformInfo`, pass-pipeline hooks (`registerPassBuilderCallbacks`, `addPassesToEmitFile`, `buildCodeGenPipeline`, `addAsmPrinter`, `createMCStreamer`).
- Configuration surface: relocation/code model (`RM`, `CMModel`), `OptLevel`, `PGOOption`, fast/global ISel toggles, outliner/debug/CFI/basic-block-sections toggles via mutating `Options`. `resetTargetOptions(const Function&)` is the per-function adjustment point.
- Dependencies: tightly coupled to IR (`Function`, `Module`, `DataLayout`), codegen (`MachineFunctionInfo`, schedulers, pass managers), MC layer (`MCAsmInfo`, `MCStreamer`, `MCSymbol`), and target analyses.
- Integration role: this is the bridge from target parser/frontend-selected options into actual backend pipelines. New PM and legacy PM both route target-specific behavior through this API.
- Risks/study notes: many virtuals default to `nullptr`, `false`, or “unsupported”; callers must respect those defaults. `DL` is explicitly cached only to avoid reparsing and is noted as context-sensitive. `Options` is `mutable`, so read paths may also mutate per-function state. Good study path: trace a concrete target subclass overriding `buildCodeGenPipeline`, `createPassConfig`, and `getTargetTransformInfo`.
