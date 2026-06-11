# Research: sources/llvm-project/clang/test/Sema/big-endian-neon-initializers.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/big-endian-neon-initializers.c`
Purpose: warns about direct vector initializers for NEON intrinsic types on big-endian ARM/AArch64. It includes `<arm_neon.h>` and contrasts intrinsic typedefs (`int32x4_t`, `float32x2_t`, etc.) with a plain vector type `v4si` that should not warn. Integration role: protects a subtle ABI/data-layout hazard where NEON lane order and C initializer semantics diverge on big-endian targets.
