# Research: sources/llvm-project/clang/test/CIR/CodeGen/pack-indexing.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/pack-indexing.cpp`
Purpose: tests C++26 pack indexing (`p...[0]`) and instantiation over scalar and complex arguments.  
Important symbols/configuration: generic `pack_indexing(auto... p)`, scalar caller, and complex caller; CIR materializes each pack element as a separate alloca and selects the first one.  
Dependencies/integration role: frontend feature coverage for a new language construct, plus ABI observations for complex returns.  
Risks/study notes: the file notes current CIR/OGCG divergence on complex calling convention lowering; the semantic focus is simple first-pack-element selection.
