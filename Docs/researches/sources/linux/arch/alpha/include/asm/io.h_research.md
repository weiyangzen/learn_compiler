# Research: sources/linux/arch/alpha/include/asm/io.h

## Purpose
`io.h` is the central Alpha architecture I/O abstraction layer. It defines virtual/physical conversion helpers, HAE management, ISA bus translation shims, chipset selection, generic wrappers over machine-vector I/O hooks, and the full public API for port I/O, MMIO, relaxed accesses, and bulk I/O helpers.

## Important APIs/data structures
- Address conversion and HAE management: `IDENT_ADDR`, `__set_hae`, `set_hae`, `virt_to_phys`, `phys_to_virt`, `isa_virt_to_bus`, `isa_bus_to_virt`, `__direct_map_base`, `__direct_map_size`.
- Generic-machine-vector wrapper generators `REMAP1/REMAP2` and `generic_*` accessors.
- Chipset selection includes for CIA, Irongate, Marvel, MCPCIA, Polaris, T2, Tsunami, Titan, or Wildfire.
- Public port/MMIO APIs: `inb/inw/inl`, `outb/outw/outl`, `readb/readw/readl/readq`, `writeb/writew/writel/writeq`, raw accessors, `ioread*`, `iowrite*`, `ioport_map`, `ioremap`, `iounmap`, `__is_ioaddr`, `__is_mmio`.
- Relaxed accessors, endian helpers, memcpy/memset-to-I/O helpers, and string I/O ops (`ins*`, `outs*`).

## Control flow
At compile time, the file either routes everything through `alpha_mv` for generic kernels or includes one chipset-specific backend. The inline wrappers then optionally expand trivial accessors based on chipset-provided `io_trivial.h` capability flags. Accessor logic adds Alpha ordering by placing `mb()` around most reads/writes and around relaxed-read forms where the architecture requires it. `__set_hae()` temporarily raises IPL, updates the cached and hardware HAE register, enforces ordering, rereads the register, and restores interrupt level.

## Dependencies
- `linux/kernel.h`, `linux/mm.h`, `asm/compiler.h`, `asm/machvec.h`, `asm/hwrpb.h`, chipset headers, and `asm-generic/io.h`.
- Alpha special instructions and platform-specific mapping hooks provided by the selected backend.

## Integration points
- This is the core include consumed by virtually all Alpha device, DMA, RTC, and platform code.
- Bridges high-level generic kernel I/O APIs to either machine-vector dispatch or chipset-specific implementations.
- Provides deprecated ISA bus translation helpers still used by legacy subsystems such as floppy/DMA.

## Risks
- This file concentrates architecture I/O semantics; mistakes affect the whole platform.
- The generic-kernel path and non-generic chipset path can behave differently, increasing configuration risk.
- Alpha’s weak ordering forces pervasive barrier decisions that trade performance for correctness.

## Test/build signals
- Build signal is broad: almost every Alpha device/platform build includes this header.
- Runtime signals include correct MMIO/PIO ordering, proper HAE updates, correct direct-map bus translations, and working device drivers across chipset variants.
