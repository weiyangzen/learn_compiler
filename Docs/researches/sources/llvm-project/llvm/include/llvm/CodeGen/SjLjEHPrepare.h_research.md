# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SjLjEHPrepare.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SjLjEHPrepare.h`
- Purpose: declares the IR function pass that prepares setjmp/longjmp exception handling.
- Important symbols: `SjLjEHPreparePass`, constructor-captured `const TargetMachine *TM`, and `run(Function &, FunctionAnalysisManager &)`.
- Dependencies: IR pass manager plus `TargetMachine` forward declaration.
- Integration role: target-aware EH lowering step before backend-specific codegen; target machine presence implies behavior may vary by ABI/platform.
- Risk: because it is a required pass carrying target state, pipeline ordering matters relative to other EH and lowering passes.
