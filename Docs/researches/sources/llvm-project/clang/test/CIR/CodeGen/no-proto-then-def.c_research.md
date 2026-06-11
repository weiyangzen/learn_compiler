# Research: sources/llvm-project/clang/test/CIR/CodeGen/no-proto-then-def.c

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/no-proto-then-def.c`
Purpose: tests taking the address of a no-prototype declaration before its prototyped definition arrives, then using it through an older function-pointer type.  
Important symbols/configuration: `default_proc()` is first declared without prototype, stored through `int (*)()`, then defined as `int default_proc(int)`; CIR checks for `cir.get_global` followed by a bitcast to `!cir.func<(...) -> !s32i>`.  
Dependencies/integration role: ensures symbol replacement during definition merging does not break earlier uses typed from K&R-style declarations.  
Risks/study notes: the main failure mode is losing the ability to bitcast the final typed function back to the originally inferred no-proto pointer type for stores/calls.
