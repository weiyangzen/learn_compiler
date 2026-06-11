# Research: sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-globals.c

Source group: `group-005178-7b7c45cb37b3`
Grouped report: `Docs/researches/groups/group-005178-7b7c45cb37b3_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-globals.c`
- Purpose: targeted test for reading and writing fixed-length RVV globals across different fixed VLEN settings.
- Important symbols/config: fixed globals `global_i64`, `global_bool1`, `global_bool4`, and conditionally `global_bool32`; `RUN` lines cover mvscale 1 and 4 only; conditional typedef/global for `bool32` depends on `__riscv_v_fixed_vlen >= 256`.
- Dependencies/integration: uses frontend RVV fixed-type attribute machinery plus `llvm.vector.insert/extract`; bool paths use byte-vector storage and bitcasts, with `bool32` requiring insert-to-larger-mask then bitcast/extract.
- Observed behavior: numeric globals are stored directly as fixed vectors of size determined by VLEN; bool globals scale in byte width with VLEN and alignment, except small mask forms like `bool32` that stay byte-sized until VLEN is large enough to exist.
- Risks/study notes: alignment changes materially with VLEN and mask density (`bool4` is align 2 at 64-bit VLEN but align 8 at 256-bit VLEN). This file is useful for understanding the object ABI side of fixed RVV storage, not just call lowering.
