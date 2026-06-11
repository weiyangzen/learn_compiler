# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CMakeLists.txt

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CMakeLists.txt`
- Purpose: defines the `LLVMGlobalISel` component library and its source inventory/link dependencies.
- Important symbols/config: source list includes translator, legalizer, combiner, regbankselect, selector, builders, and value-tracking pieces; depends on generated `intrinsics_gen`.
- Dependencies: links against `Analysis`, `CodeGen`, `CodeGenTypes`, `Core`, `MC`, `SelectionDAG`, `Support`, `Target`, `TransformUtils`; public headers come from `llvm/CodeGen/GlobalISel`.
- Integration role: build-system aggregation point for GlobalISel implementation units.
- Risks: library membership here controls compilation/link inclusion; omissions or dependency drift would surface as build/link failures rather than runtime behavior.
- Study notes: useful as a map of major GlobalISel subsystems and their rough layering.
