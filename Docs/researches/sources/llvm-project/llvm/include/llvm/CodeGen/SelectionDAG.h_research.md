# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SelectionDAG.h

Source group: `group-006179-c34213262915`
Grouped report: `Docs/researches/groups/group-006179-c34213262915_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SelectionDAG.h`

- Purpose: declares `SelectionDAG`, LLVM’s central target-independent DAG representation for instruction selection and pre-isel codegen transformations, plus supporting debug/type/CSE infrastructure.
- Important symbols: `SDVTListNode` for interned result-type lists; `SDDbgInfo` for detached debug-value/label tracking; `SelectionDAG` itself; nested listener RAII types `DAGUpdateListener`, `DAGNodeDeletedListener`, `DAGNodeInsertedListener`; and `FlagInserter` for scoped propagation of `SDNodeFlags`.
- Core state: target/context handles (`TM`, `TLI`, `TSI`, `LibInfo`, `MMI`, `ORE`, etc.), node storage (`AllNodes`, `NodeAllocator`, `CSEMap`, operand recyclers), root/entry nodes, debug info, extra per-node metadata (`SDEI`), and `NewNodesMustHaveLegalTypes`.
- Major APIs: initialization/clearing (`init`, `clear`), legalization/combining (`Combine`, `LegalizeTypes`, `Legalize`, `LegalizeVectors`), node creation (`getNode`, constants, registers, memory ops, atomics, vector ops, machine nodes), mutation/CSE-aware replacement (`UpdateNodeOperands`, `ReplaceAllUses*`, `MorphNodeTo`, `SelectNodeTo`), topological management, dead-node deletion, debug transfer/salvage, and extensive known-bits/range/poison/FP reasoning helpers.
- Dependencies: this header sits at the center of CodeGen and pulls in `SelectionDAGNodes`, `MachineFunction`, memory operand types, pass-manager hooks, IR metadata/constants/types, target lowering/runtime library interfaces, allocators, and many analysis helpers.
- Integration role: used by `SelectionDAGBuilder` to lower IR into DAG form, by combines/legalizers to rewrite it, and by `SelectionDAGISel` to pattern-match and morph nodes into target machine opcodes. It also preserves debug metadata and per-node callsite/heap/PC-section/MMRA information across transformations.
- Risks: this API mixes ownership, uniquing, mutation, and analysis in one large surface area. Many operations explicitly warn that pointers into the DAG may be invalidated after legalization or deep rewrites. Correct use of chain/glue results, memory ordering helpers, and `UpdateListeners` is critical for backend correctness.
- Study notes: organize study around subsystems rather than the full method list: 1) node uniquing and storage, 2) DAG root/chain discipline, 3) legalization/combine pipeline, 4) memory node builders and MMOs, 5) analysis helpers (`computeKnownBits`, ranges, poison), 6) machine-node selection/morphing, 7) debug-value side tables.
