# Research: sources/linux/arch/powerpc/kernel/dma-mask.c

## Purpose
Provides the architecture hook for setting a device DMA mask through the platform machine descriptor when a platform-specific policy exists.

## Important APIs/data structures
- `arch_dma_set_mask(struct device *dev, u64 dma_mask)`, exported.
- Uses `ppc_md.dma_set_mask`.

## Control flow
- The function simply checks whether the platform supplied a `dma_set_mask` callback and delegates to it if present.
- No fallback behavior is implemented here.

## Dependencies
- Depends on generic DMA mapping headers and the PowerPC machine descriptor in `<asm/machdep.h>`.

## Integration points
- Called by generic DMA mask management code on PowerPC.
- Lets platform firmware or host bridge logic apply extra bookkeeping when DMA mask changes.

## Risks
- Silent no-op when `ppc_md.dma_set_mask` is absent means platforms must ensure generic behavior is sufficient.
- Any platform callback bug affects all device DMA aperture updates.

## Test/build signals
- Build signal is trivial successful export and linkage.
- Runtime signal is platform-specific DMA mask changes taking effect where a `ppc_md.dma_set_mask` hook is provided.
