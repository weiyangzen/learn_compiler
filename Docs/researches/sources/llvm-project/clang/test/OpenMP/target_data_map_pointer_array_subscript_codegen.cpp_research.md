# Research: sources/llvm-project/clang/test/OpenMP/target_data_map_pointer_array_subscript_codegen.cpp

Source group: `group-005919-19638bf3c3c5`
Grouped report: `Docs/researches/groups/group-005919-19638bf3c3c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_data_map_pointer_array_subscript_codegen.cpp`
- Purpose: verifies `target enter data` mapping when the mapped expression is a pointer array subscript or a subscripted pointer field.
- Important symbols/config:
  - `declare target` block defines `MyObject` and global `MyObject *objects`.
  - `main` emits:
    - `map(to: objects[1:1])`,
    - `map(to: objects[1].arr[0:1])`.
  - FileCheck expects two-entry mappings each time:
    - object/data section entry,
    - attach entry for the pointer base (`objects` or `objects[1].arr`).
- Dependencies: declare-target global visibility, pointer-subscript mapping lowering, attach semantics.
- Integration role: regression coverage for pointer-array-section lowering in target data motion, especially nested field accesses.
- Risks: sensitive to base-pointer choice and exact GEP sequence.
- Study notes: concise example of how OpenMP maps a pointee slice and separately maps the owning pointer object.
