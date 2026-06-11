# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-vector-callingconv-llvm-ir.cpp

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-vector-callingconv-llvm-ir.cpp`
- Purpose: C++ analog of the previous file, verifying mangled names and the same vector/VLS calling convention lowering.
- Important symbols/config: mirrors the C coverage for `[[riscv::vector_cc]]` and `[[riscv::vls_cc]]`, but checks mangled symbols such as `_Z3baru15__rvv_int32m1_t`.
- Dependencies: `<riscv_vector.h>`, C++11, `+v` and `+zve32x`.
- Integration role: ensures attribute semantics and ABI coercions survive C++ name mangling and class/struct type handling.
- Risks: inherits all ABI brittleness from the C test plus mangling dependence.
- Study notes: useful when tracing whether a failure is in ABI lowering or just in C++ declaration/name handling.
