# Research: sources/llvm-project/llvm/include/llvm/CodeGen/WasmEHInfo.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/WasmEHInfo.h`
Purpose: tiny header defining WebAssembly EH tag IDs used by codegen/runtime conventions. Important symbols/configuration: `WebAssembly::Tag` enum with `CPP_EXCEPTION = 0` and `C_LONGJMP = 1`. Dependencies are none beyond namespace scope. Integration role: shared symbolic constants for wasm EH lowering/instrumentation. Risks/study notes: because these are ABI-facing numeric tags, changing values would be externally visible.
