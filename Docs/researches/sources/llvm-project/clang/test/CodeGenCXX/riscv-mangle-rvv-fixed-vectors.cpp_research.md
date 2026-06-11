# Research: sources/llvm-project/clang/test/CodeGenCXX/riscv-mangle-rvv-fixed-vectors.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/riscv-mangle-rvv-fixed-vectors.cpp`
Very large mangling test for fixed-length RVV vector typedefs created with `riscv_rvv_vector_bits(__riscv_v_fixed_vlen * scale)` across many LMUL/element-type combinations and multiple `mvscale` settings. The important symbols are the mangled template instantiations `S<fixed_*_t>`; this file’s role is ABI naming stability, with risk concentrated in encoded VLEN math.
