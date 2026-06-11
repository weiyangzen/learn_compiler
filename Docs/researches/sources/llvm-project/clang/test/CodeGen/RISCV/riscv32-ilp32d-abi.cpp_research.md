# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv32-ilp32d-abi.cpp

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv32-ilp32d-abi.cpp`
- Purpose: targeted C++ regression tests for `ilp32d` ABI flattening when empty subobjects precede FP or complex members.
- Important symbols/config: structs like `empty_float2`, `empty_double2`, `empty_float_double`, and complex variants; checks confirm returned/passed pieces still flatten to FP scalars.
- Dependencies: `riscv32`, `+f +d`, ABI `ilp32d`.
- Integration role: supplements the huge C ABI suite with C++ empty-class layout cases that affect flattening and padding.
- Risks: depends on Itanium C++ layout of empty members and the exact padding struct types shown in comments.
- Study notes: empty subobjects do not block FP flattening; IR comments explicitly show inserted padding arrays.
