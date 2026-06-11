# Research: sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-bitcast.c

Source group: `group-005178-7b7c45cb37b3`
Grouped report: `Docs/researches/groups/group-005178-7b7c45cb37b3_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-bitcast.c`
- Purpose: codegen test for `__attribute__((riscv_rvv_vector_bits(...)))` when fixed-length RVV objects are embedded in structs and accessed through fields, especially where Clang must bridge fixed storage and scalable IR vector types.
- Important symbols/config: typedefs for RVV scalar/vector and mask types; fixed aliases like `fixed_int64m1_t`, `fixed_float64m1_t`, `fixed_bool1_t`; `DEFINE_STRUCT` macro creates `{ x, y[3] }` layouts; `RUN` lines vary `-mvscale-min/max` across 1/2/4 to force 64/128/256-bit fixed VLENs.
- Dependencies/integration: uses target builtins/types (`__rvv_*`, `__riscv_v_fixed_vlen`) and checks LLVM bridging intrinsics such as `llvm.vector.insert.*` and `llvm.vector.extract.*`. Bool masks additionally use `bitcast` between byte vectors and `<vscale x ... x i1>`.
- Observed behavior: struct field offsets scale with fixed VLEN (`y[0]` starts at 8/16/32 bytes for `int64m1`/`float64m1`); scalar numeric vectors are loaded/stored as fixed vectors then inserted/extracted into scalable IR; `vbool1_t` storage is byte-packed and reinterpreted.
- Risks/study notes: mask layout is not “native i1 in memory”; it is byte-vector storage plus IR bitcasts. TBAA is forced to omnipotent char, so aliasing expectations are deliberately loose here. Preprocessor-gated bool types (`bool16/32/64`) define coverage expectations for larger fixed VLENs, but the visible checked functions only exercise `bool1`.
