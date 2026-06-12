# Research: sources/linux/arch/m68k/include/asm/kmap.h

## Purpose
Defines m68k I/O remapping helpers and trivial port mapping shims used by drivers and MMIO subsystems.

## Important APIs/Data Structures
- Exposes `__ioremap()`, `iounmap()`, and inline wrappers `ioremap()`, `ioremap_wt()`, `memset_io()`, `memcpy_fromio()`, `memcpy_toio()`, `ioport_map()`, and `ioport_unmap()`.
- Publishes cache-mode constants such as `IOMAP_NOCACHE_SER` and `IOMAP_WRITETHROUGH`.

## Control Flow
- On MMU builds, `ioremap()` family calls flow into `__ioremap()` with an explicit cache policy.
- Port mapping is a trivial cast/unmap no-op, reflecting the architecture's port access model.

## Dependencies
- MMU-only remap support depends on `arch/m68k/mm/kmap.c` for `__ioremap()` and `iounmap()`.

## Integration Points
- This is the primary path drivers use to obtain `__iomem` mappings on MMU-enabled m68k.
- It also backs generic memcpy/memset-over-MMIO operations with compiler builtins.

## Risks
- Cache policy selection is architecture-specific; mapping device regions with the wrong mode risks stale data or ordering bugs.
- `ioport_map()` being a raw cast means callers must already understand the platform's port-address semantics.

## Test/Build Signals
- Build signal is successful linking of MMU kernels against `kmap.c`.
- Runtime validation includes mapping/unmapping device ranges and confirming IO copies behave correctly on real MMIO hardware.
