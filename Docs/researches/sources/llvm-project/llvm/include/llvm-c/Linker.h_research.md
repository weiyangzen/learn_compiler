# Research: sources/llvm-project/llvm/include/llvm-c/Linker.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/Linker.h`
- Purpose: minimal C interface for module linking.
- Important symbols/config: compatibility enum `LLVMLinkerMode` is retained but documented as ineffective; real API is `LLVMLinkModules2`.
- Dependencies/integration: uses `LLVMModuleRef`; intended for IR/module composition before optimization or code generation.
- Risks/study notes: source module is destroyed on link, and diagnostics are not returned directly from the function but are expected through LLVM’s diagnostic handler infrastructure.
