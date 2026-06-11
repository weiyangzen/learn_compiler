# Research: sources/llvm-project/clang/test/CodeGenCXX/riscv-rvv-fixedtypeinfo.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/riscv-rvv-fixedtypeinfo.cpp`
RTTI/typeinfo coverage for fixed-length RVV vector types, checking that each emits a `__fundamental_type_info`-based descriptor with the expected mangled type string across different fixed VLENs. It depends on the same fixed-vector typedef machinery as the mangling test, but validates typeid emission rather than function names.
