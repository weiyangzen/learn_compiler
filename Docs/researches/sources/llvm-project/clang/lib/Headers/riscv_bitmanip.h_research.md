# Research: sources/llvm-project/clang/lib/Headers/riscv_bitmanip.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/riscv_bitmanip.h`
Purpose: exposes RISC-V bit-manipulation (`Zb*`) intrinsics via builtin wrappers and capability macros.

Important symbols/configuration:
- Defines capability macros: `__riscv_intrinsic_b`, `zbb`, `zbc`, `zbkb`, `zbkc`, `zbkx`.
- Includes `<stdint.h>` and uses `extern "C"` for C++.
- Availability is controlled by `__riscv_zbb`, `__riscv_zbkb`, `__riscv_zbc`, `__riscv_zbkc`, `__riscv_zbkx`, plus `__riscv_xlen`.

Dependencies:
- Uses builtins such as `__builtin_riscv_orc_b_*`, `clz/ctz`, `brev8`, `zip/unzip`, `clmul*`, `xperm*`.
- Some wrappers intentionally map to generic builtins like `__builtin_popcount`, `__builtin_bswap*`, and rotate builtins.

Integration role:
- ISA-extension-specific facade that normalizes names and separates 32-bit vs 64-bit entry points.

Risks:
- API surface is heavily gated; absent extension macros mean symbols simply do not exist.
- Some operations are exposed as macros elsewhere in LLVM headers, but this file mostly uses `static inline`; callers should watch for overload/ODR style differences.
- Using generic builtins for some ops means semantic dependence on compiler lowering rather than a dedicated RISC-V builtin.

Study notes:
- This is a clean map from extension families to functions.
- The `__riscv_xlen` split is central: several intrinsics only exist on one XLEN.
- `zbb || zbkb` sharing for `rev8/rol/ror` shows deliberate API deduplication across extension families.
