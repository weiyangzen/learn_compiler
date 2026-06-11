# Research: sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsBasicUsage/OrcV2CBindingsBasicUsage.c

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsBasicUsage/OrcV2CBindingsBasicUsage.c`
Purpose: smallest end-to-end ORCv2 C API example that builds IR, wraps it in a `ThreadSafeModule`, adds it to `LLJIT`, looks up `sum`, and executes it.
Important symbols/configuration: `createDemoModule` creates `sum(i32,i32)` IR; `LLVMOrcCreateNewThreadSafeContextFromLLVMContext`; `LLVMOrcCreateNewThreadSafeModule`; `LLVMOrcLLJITAddLLVMIRModule`; cleanup contract where failed add requires manual `LLVMOrcDisposeThreadSafeModule`.
Dependencies: C API headers for core IR building, error handling, LLJIT, support, native target init.
Integration role: reference baseline for later examples that add transforms, laziness, dumping, or custom memory.
Risks: native init return values ignored; no verifier pass before JITing; function pointer cast assumes lookup result is directly callable in-process.
Study notes: ownership transitions are the key lesson here: `TSM` ownership stays local until `LLVMOrcLLJITAddLLVMIRModule` succeeds.
