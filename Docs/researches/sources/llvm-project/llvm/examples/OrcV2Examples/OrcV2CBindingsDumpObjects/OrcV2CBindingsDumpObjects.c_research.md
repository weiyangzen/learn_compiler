# Research: sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsDumpObjects/OrcV2CBindingsDumpObjects.c

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsDumpObjects/OrcV2CBindingsDumpObjects.c`
Purpose: demonstrates attaching an object transform that writes each generated object to disk before/while JITing.
Important symbols/configuration: `LLVMOrcCreateDumpObjects("", "")`; callback adapter `dumpObjectsTransform`; `LLVMOrcObjectTransformLayerSetTransform(LLVMOrcLLJITGetObjTransformLayer(J), ...)`.
Dependencies: same core ORCv2 C API as `BasicUsage`; relies on object transform layer support inside LLJIT.
Integration role: example of observing/emitting JIT-produced object files without changing front-end IR generation.
Risks: `createDemoModule` omits `LLVMDisposeBuilder`, so builder leaks; dump directory / identifier defaults are empty strings, so behavior depends on LLVM's internal defaults; transform callback passes `DumpObjects` through raw `void *` context.
Study notes: the transform contract is buffer-in/buffer-out with `LLVMErrorRef`; useful for caching, auditing, or post-processing JIT objects.
