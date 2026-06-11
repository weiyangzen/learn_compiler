# Research: sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsRemovableCode/OrcV2CBindingsRemovableCode.c

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsRemovableCode/OrcV2CBindingsRemovableCode.c`
Purpose: shows how to attach a module to a `ResourceTracker`, execute it, remove it, then verify the symbol can no longer be resolved.
Important symbols/configuration: `LLVMOrcJITDylibCreateResourceTracker`; `LLVMOrcLLJITAddLLVMIRModuleWithRT`; `LLVMOrcResourceTrackerRemove`; `LLVMOrcReleaseResourceTracker`.
Dependencies: same as basic LLJIT sample.
Integration role: demonstrates code unloading / symbol invalidation mechanics inside a JITDylib.
Risks: `RT` is released unconditionally in `jit_cleanup`; if creation had failed earlier this could be uninitialized; second lookup error is expected and printed, but does not change `MainResult`, so success depends on intended-path behavior; resource removal does not protect against stale function pointers already called earlier.
Study notes: distinction between removing tracked definitions and destroying the whole JIT is important for dynamic plugin-like use cases.
