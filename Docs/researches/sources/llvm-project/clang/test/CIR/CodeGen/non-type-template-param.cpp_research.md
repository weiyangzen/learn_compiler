# Research: sources/llvm-project/clang/test/CIR/CodeGen/non-type-template-param.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/non-type-template-param.cpp`
Purpose: confirms instantiation-time constant substitution for a non-type template parameter.  
Important symbols/configuration: `template_foo<1>()` and local `a = N + 5`; CIR shows explicit constants and `cir.add`, while LLVM/OGCG collapse to store `6`.  
Dependencies/integration role: basic template constant-evaluation sanity check for CIR frontend lowering.  
Risks/study notes: useful as a minimal “constant dependent expression becomes concrete IR” check; nothing ABI-heavy beyond correct instantiation.
