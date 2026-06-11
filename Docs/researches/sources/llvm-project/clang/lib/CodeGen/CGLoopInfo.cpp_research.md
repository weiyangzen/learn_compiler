# Research: sources/llvm-project/clang/lib/CodeGen/CGLoopInfo.cpp

Source group: `group-004880-59cf1c611a53`
Grouped report: `Docs/researches/groups/group-004880-59cf1c611a53_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGLoopInfo.cpp`
- Purpose: constructs `llvm.loop` metadata and parallel access-group metadata from Clang loop hints, OpenCL/HLSL unroll hints, code alignment, and must-progress state.
- Important symbols: the metadata pipeline is layered through `createFullUnrollMetadata` -> `createLoopDistributeMetadata` -> `createLoopVectorizeMetadata` -> `createUnrollAndJamMetadata` -> `createPartialUnrollMetadata` -> `createPipeliningMetadata`; `LoopInfo::finish` finalizes distinct loop IDs and handles parent/child unroll-and-jam followups; `LoopInfoStack::push` parses AST attrs into staged `LoopAttributes`; `InsertHelper` attaches `llvm.access.group` and backedge `MD_loop`.
- Dependencies/integration: depends on AST loop hint attrs (`LoopHintAttr`, `OpenCLUnrollHintAttr`, `HLSLLoopHintAttr`, `CodeAlignAttr`), `CodeGenOptions`, and LLVM metadata/CFG APIs. It is used incrementally while emitting loop bodies and instructions.
- Risks: transform ordering is subtle and encoded by followup metadata names; some enable/disable states are implied by numeric hints rather than explicit flags; nested-loop handling clears staged attrs after `push`, so missing staging at the right point changes semantics; many invalid combinations go through `llvm_unreachable`.
- Study notes: vectorization followups deliberately add `llvm.loop.isvectorized`; parent unroll-and-jam can split a child loop’s attributes into “before jam” and “after jam” phases, which is the most nontrivial control-flow in this file.
