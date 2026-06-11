# Research: sources/llvm-project/llvm/include/llvm-c/TargetMachine.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/TargetMachine.h`
- Purpose: C bindings for target discovery and `TargetMachine` construction/configuration/emission.
- Important symbols/config: `LLVMTargetRef`, `LLVMTargetMachineRef`, `LLVMTargetMachineOptionsRef`; enums for optimization level, relocation model, code model, output file type, and GlobalISel abort mode; APIs for target lookup, capability queries, option setters, machine creation, triple/CPU/feature retrieval, data-layout creation, code emission to file or memory buffer, host triple/CPU detection, and analysis-pass injection.
- Dependencies/integration: builds directly on `Target.h` and `Types.h`; feeds both static codegen and JIT target setup, and is consumed by `LLJIT`/`Orc` builder APIs.
- Risks/study notes: there are two configuration styles: old monolithic `LLVMCreateTargetMachine` and newer options-object-based construction. Returned strings and memory buffers require explicit cleanup, and emission APIs still use `char **ErrorMessage` rather than `LLVMErrorRef`.
