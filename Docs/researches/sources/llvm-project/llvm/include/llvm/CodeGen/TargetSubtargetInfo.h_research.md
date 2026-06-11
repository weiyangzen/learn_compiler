# Research: sources/llvm-project/llvm/include/llvm/CodeGen/TargetSubtargetInfo.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/TargetSubtargetInfo.h`
Purpose: declares the generic subtarget interface that exposes target-selected instruction, frame, lowering, scheduling, and register-bank behavior to codegen. Important symbols/configuration: accessors for `TargetInstrInfo`, `TargetFrameLowering`, `TargetLowering`, GISel pieces (`CallLowering`, `InstructionSelector`, `LegalizerInfo`, `RegisterBankInfo`), scheduler controls (`enableMachineScheduler`, `overrideSchedPolicy`, mutations, anti-dep mode), codegen feature hooks (`enableAtomicExpand`, `useAA`, `enableSubRegLiveness`, `classifyGlobalFunctionReference`, macro fusion). Dependencies include `MCSubtargetInfo`, scheduler registries, PBQP constraints, macro fusion, and numerous MIR-level types. Integration role: per-subtarget policy hub that lets one backend vary behavior by CPU/features without changing the rest of LLVM. Risks/study notes: many hooks default to permissive or disabled behavior, so backend quality depends on selectively overriding the right ones; because these objects “may change during compilation”, caching them across functions is explicitly unsafe.
