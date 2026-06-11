# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/load-store.c

Source group: `group-005741-c7660812f84d`
Grouped report: `Docs/researches/groups/group-005741-c7660812f84d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/load-store.c`
This file tests MVE load/store intrinsics across normal-width, byte-extending, halfword-extending, and predicated forms. It uses `+mve.fp` because float load/store cases are included, and the checks focus on ordinary vector loads/stores, `llvm.masked.load`, and `llvm.masked.store` rather than target-specific backend instructions.

Important symbol families are `vld1q`/`vst1q`, `vldrbq`/`vstrbq`, `vldrhq`/`vstrhq`, and `vldrwq`/`vstrwq`, with `_z_` or `_p_` suffixed predicated variants. Regular full-width operations lower to plain vector `load`/`store` with element-size-derived alignment. Byte/halfword extending loads add `sext` or `zext` after smaller vector loads. Narrowing stores truncate before storing smaller vector element widths. Predicated loads use `llvm.masked.load.*` with zero-initializer passthrough, while predicated stores use `llvm.masked.store.*`; `mve_pred16_t` is always converted through `llvm.arm.mve.pred.i2v.*`.

Dependencies are `<arm_mve.h>`, LLVM masked memory intrinsics, and MVE predicate conversion intrinsics. Integration role: this file checks that the header APIs map cleanly onto generic LLVM memory IR, including alignment, narrowing/widening semantics, and zeroing behavior for masked loads. Risks: these tests validate frontend lowering only, not memory legality or backend instruction choice; they also assume specific alignment values and IR shapes that can be brittle under optimizer changes.

Study notes: this file is useful for distinguishing three classes of MVE memory ops: direct vector memory access, widening loads, and narrowing stores. The predicated forms clearly show LLVM’s generic masked-memory model, which is central to later backend lowering.
