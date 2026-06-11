# Research: sources/llvm-project/llvm/include/llvm/LTO/legacy/UpdateCompilerUsed.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/LTO/legacy/UpdateCompilerUsed.h`
Purpose: declares a utility to rebuild `llvm.compiler_used` metadata so required globals survive optimization/codegen. Important symbol: `updateCompilerUsed(Module&, const TargetMachine&, const StringSet<>&)`. Dependencies: LLVM IR `Module`, `GlobalValue`, target machine, set of asm undefined refs. Integration role: likely called late in LTO/IR lowering when inline asm references or libcalls would otherwise be dropped. Risks/study notes: behavior is intentionally narrow and target-aware; callers must provide a correct `AsmUndefinedRefs` set or preservation can be incomplete.
