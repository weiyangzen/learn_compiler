# Research: sources/llvm-project/clang/test/CIR/CodeGen/paren-init-list-eh.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/paren-init-list-eh.cpp`
Purpose: tests exception-safe aggregate/paren-style initialization when subobject constructors can throw and destructors must unwind correctly.  
Important symbols/configuration: `Struk`, `Outer`, and `test_init_list_with_dtor`; CIR uses nested `cir.cleanup.scope` regions with `cleanup eh` and final object-dtor cleanup.  
Dependencies/integration role: validates CIR exception-region lowering for partially initialized aggregates and alignment with LLVM invoke/landingpad structure.  
Risks/study notes: cleanup ordering is the key: if `s2` construction throws, only `s1` is destroyed before resume; successful construction still registers whole-object cleanup.
