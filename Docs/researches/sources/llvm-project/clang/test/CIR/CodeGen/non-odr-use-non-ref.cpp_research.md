# Research: sources/llvm-project/clang/test/CIR/CodeGen/non-odr-use-non-ref.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/non-odr-use-non-ref.cpp`
Purpose: tests non-ODR-use and alignment behavior for static arrays, range-for lowering, and destructor calls on differently aligned non-trivial objects.  
Important symbols/configuration: private array `_ZL1a`, types `NonTrivialDestructor` and `BiggerNonTrivialDestructor`; checks emphasize stored global address alignment and destructor call `llvm.align`.  
Dependencies/integration role: covers a mix of global constant referencing and cleanup-call metadata generation.  
Risks/study notes: alignment is the real point here; destructor calls must inherit the correct object alignment from type size/layout, not a default byte alignment.
