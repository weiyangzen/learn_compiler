# Research: sources/linux/arch/riscv/mm/cache-ops.c

## Purpose
Stores and exports the platform-specific nonstandard cache maintenance operations used by the noncoherent DMA path.

## Important APIs/data structures
- Global `struct riscv_nonstd_cache_ops noncoherent_cache_ops`.
- `riscv_noncoherent_register_cache_ops(const struct riscv_nonstd_cache_ops *ops)`.

## Control flow
- Registration is simple assignment into the global structure if a non-NULL ops table is provided.

## Dependencies
- `asm/dma-noncoherent.h` for the ops structure definition.

## Integration points
- [`dma-noncoherent.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/riscv/mm/dma-noncoherent.c) consults this global before using standard CMO operations.
- Platform code can register implementation-specific cache maintenance callbacks at init time.

## Risks
- The global is write-once in intent but not enforced beyond `__ro_after_init` on the storage; ordering of registration versus use matters.

## Test/build signals
- Built only when nonstandard cache-op support is configured.
- Runtime signal is noncoherent DMA using platform callbacks instead of generic CMO instructions.
