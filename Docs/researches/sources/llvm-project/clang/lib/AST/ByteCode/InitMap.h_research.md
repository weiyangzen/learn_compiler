# Research: sources/llvm-project/clang/lib/AST/ByteCode/InitMap.h

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/InitMap.h`
Purpose: Declares the compact initialization/lifetime bitmap for primitive arrays and its pointer-sized wrapper.

Important symbols/configuration: `InitMap` stores `NumElems`, `UninitFields`, `DeadFields`, and heap-owned `uint64_t[] Data`; `numFields(N)` allocates space for both initialization and lifetime bitsets. `InitMapPtr` uses tagged pointer values: `0` for no map, `1` for “all initialized,” otherwise an actual `InitMap *`.

Dependencies: Standard library only.

Integration role: Used inside array descriptors/storage to avoid per-element descriptors for primitive arrays while still tracking partial initialization and lifetime.

Risks: Tagged-pointer encoding assumes aligned heap pointers never collide with sentinel `1`. Wrapper semantics mean “no init map” and “all initialized” are distinct states.

Study notes: This is a compact optimization layer; understand it before interpreting primitive-array checks in `Pointer`/`EvaluationResult` code.
