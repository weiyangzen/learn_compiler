# Research: sources/llvm-project/clang/test/CIR/CodeGen/no-proto-fn-ptr-global-init.c

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/no-proto-fn-ptr-global-init.c`
Purpose: ensures global initializers referencing no-prototype functions remain type-correct when later declarations/definitions refine the prototype.  
Important symbols/configuration: structs `S1`..`S4` store function pointers of prototype and no-prototype forms; checks focus on record type definitions and `#cir.global_view<@f*>` initializer types.  
Dependencies/integration role: guards CIR type validity when symbol declarations are replaced during semantic analysis but existing global initializers already captured the symbol.  
Risks/study notes: the core risk is stale function-pointer type in a global constant record; CIR must use the field’s pointer type, not the current `FuncOp` signature, after redeclaration merging.
