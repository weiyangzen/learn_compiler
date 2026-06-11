# Research: sources/llvm-project/clang/lib/Headers/sifive_vector.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/sifive_vector.h`
Purpose: vendor-specific SiFive RISC-V vector/tile intrinsic convenience header layered on top of `riscv_vector.h`.

Important symbols/configuration:
- Includes `"riscv_vector.h"` and enables `#pragma clang riscv intrinsic sifive_vector`.
- Defines many extension capability macros such as `__riscv_intrinsic_xsfmm32a*`, `xsfmmbase`, `xsfvcp`, `xsfvf*`, `xsfvqmacc*`.
- Most of the file is macro adapters that specialize generic builtin-like forms such as `__riscv_sf_vc_x_se`, `__riscv_sf_vc_i_se`, `__riscv_sf_vsettnt`, `__riscv_sf_vsettm`, `__riscv_sf_vsettn`, `__riscv_sf_vsettk`, `__riscv_sf_vtzero_t` for element width/LMUL variants.
- Additional variants appear under `__riscv_v_elen >= 64` and some `__riscv_xlen >= 64`.

Dependencies:
- Strongly depends on underlying declarations coming from `riscv_vector.h` plus pragma-driven intrinsic generation.
- Uses many compile-time constants for element width and LMUL encodings.

Integration role:
- Macro expansion layer that makes the underlying SiFive vector/tile primitives ergonomic and type/shape-specific.

Risks:
- This is macro-heavy, not type-safe.
- Several macros include trailing semicolons, which can be awkward in expression contexts.
- Correctness depends on hidden lower-level intrinsics not shown here; this file is largely parameterization glue.

Study notes:
- Read it as a naming/encoding table, not as executable logic.
- The pattern is “public descriptive macro name” -> “generic primitive plus encoded SEW/LMUL/tile-width constants”.
