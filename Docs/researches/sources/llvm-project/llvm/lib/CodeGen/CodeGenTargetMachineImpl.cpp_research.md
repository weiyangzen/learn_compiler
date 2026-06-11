# Research: sources/llvm-project/llvm/lib/CodeGen/CodeGenTargetMachineImpl.cpp

Source group: `group-006276-61dee189d845`
Grouped report: `Docs/researches/groups/group-006276-61dee189d845_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/CodeGenTargetMachineImpl.cpp`
- Purpose: wires `CodeGenTargetMachineImpl` to LLVM’s MC/codegen stack by initializing target MC metadata, building the standard codegen pass pipeline, and creating assembly/object/null output streamers.
- Important symbols: hidden CLI flags `trap-unreachable` and `no-trap-after-noreturn`; `initAsmInfo`; `addPassesToGenerateCode`; `createMCStreamer`; `addPassesToEmitFile`; `addPassesToEmitMC`.
- Dependencies: target-provided factories from `Target`/`TargetRegistry` (`createMCRegInfo`, `createMCInstrInfo`, `createMCAsmInfo`, `createMCCodeEmitter`, `createMCAsmBackend`, `createAsmPrinter`, streamers), pass infrastructure (`PassManagerBase`, `TargetPassConfig`, `MachineModuleInfoWrapperPass`), and analysis setup (`TargetLibraryInfo`, `RuntimeLibraryInfoWrapper`).
- Integration role: this is the central handoff from `TargetMachine` configuration to concrete backend execution; it installs target/library/runtime passes, invokes global target pass-config callbacks, and decides whether to finish with asm/object emission or MIR printing.
- Risks: many target factory calls are nullable/failable; object emission hard-fails if code emitter/backend are unavailable, and MC asm option strings can reject with `StringError`. `addPassesToEmitMC` also mutates `Options.MCOptions.EmitDwarfUnwind` to `Always` for JIT, so callers rely on that side effect.
- Study notes: the control split is “common codegen passes first, then either full pipeline + `AsmPrinter` or limited pipeline + MIR printer”; `CodeGenFileType::Null` is explicitly for testing/perf, not user output.
