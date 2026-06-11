# Research: sources/llvm-project/llvm/lib/Target/DirectX/DirectXTargetMachine.cpp

Source group: `group-006500-519a0f17120d`
Grouped report: `Docs/researches/groups/group-006500-519a0f17120d_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DirectXTargetMachine.cpp`
Purpose: main DirectX target initialization and pipeline configuration. Important symbols: `LLVMInitializeDirectXTarget()`, `DXILTargetObjectFile`, `DirectXPassConfig::addCodeGenPrepare()`, `DirectXTargetMachine` ctor, `addPassesToEmitFile()`, `registerPassBuilderCallbacks()`, and `DirectXTargetLowering` ctor. Dependencies: many DXIL transformation passes, MC section support, pass builder, codegen infrastructure. Integration role: defines the backend pipeline: legalization/resource/metadata passes, final prepare, then either pretty-print, raw DXIL write, or embed DXIL and emit DXContainer via asm printer. Risks/study notes: object-file path behavior depends on `willCompleteCodeGenPipeline()`; pass order is critical because writer has many unsupported cases and assumes earlier cleanup.
