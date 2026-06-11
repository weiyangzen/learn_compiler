# Research: sources/llvm-project/clang/test/CodeGenCXX/pfp-struct-gep.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pfp-struct-gep.cpp`
Purpose: verifies PFP instrumentation when field access is expressed through normal struct GEPs. Important symbols: non-standard-layout `S`, `load_pointers`, `store_pointers`; checks pin the exact GEP then `llvm.protected.field.ptr` sequence. Dependencies/integration: experimental tagged PFP. Risks/study notes: complements the higher-level PFP tests by checking low-level address computation shape.
