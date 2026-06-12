# Research: sources/linux/arch/mips/include/asm/mach-tx49xx/kmalloc.h

## Purpose
This header sets the minimum DMA-safe alignment for TX49xx allocations. It ensures that generic slab and kmalloc users respect the platform's L1 cache line size when preparing DMA buffers.

## Important APIs/data structures
- `ARCH_DMA_MINALIGN`: defined as `L1_CACHE_BYTES`.

## Control flow
There is no runtime control flow. The allocator and DMA subsystems consume the macro during compilation and structure layout decisions.

## Dependencies
- Requires `L1_CACHE_BYTES` to be defined by the MIPS cache configuration headers.

## Integration points
- Used by generic allocator code to align kmalloc caches and prevent DMA aliasing or partial cache-line sharing.
- Indirectly affects device drivers that allocate coherent or streaming DMA buffers from generic APIs.

## Risks
- If `L1_CACHE_BYTES` is incorrect for a TX49xx configuration, buffer alignment bugs will appear system-wide.
- The header is intentionally minimal, so the rationale is encoded only by convention.

## Test/build signals
- Build signal is that generic allocation code sees `ARCH_DMA_MINALIGN`.
- Runtime signals are cache-safe DMA behavior and absence of data corruption on driver I/O paths.
