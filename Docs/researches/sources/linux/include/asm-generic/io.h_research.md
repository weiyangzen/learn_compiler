# Research: sources/linux/include/asm-generic/io.h

## Purpose
Provides the generic I/O accessor layer: raw reads/writes, relaxed and ordered MMIO accessors, port I/O defaults, memcpy-to/from-IO helpers, and resource mapping helpers.

## Important APIs/Data Structures
- Inline functions: `rwmmio_tracepoint_enabled`, `log_post_write_mmio`, `log_read_mmio`, `log_post_read_mmio`, `__raw_readb`, `__raw_readw`, `__raw_readl`, `__raw_readq`, `__raw_writeb`, `__raw_writew`, `__raw_writel`, `__raw_writeq`, `readb`, `readw`, `readl`, `readq`, `writeb`, `writew`, and 68 more.
- Macros and aliases: `__io_br()`, `__io_ar(v)`, `__io_ar(v)`, `__io_bw()`, `__io_bw()`, `__io_aw()`, `__io_pbw()`, `__io_paw()`, `__io_pbr()`, `__io_par(v)`, `rwmmio_tracepoint_enabled(tracepoint)`, `rwmmio_tracepoint_enabled(tracepoint)`, `__raw_readb`, `__raw_readw`, `__raw_readl`, `__raw_readq`, `__raw_writeb`, `__raw_writew`, and 96 more.
- Data declarations: 3 extern declaration(s).

## Control Flow
Callers enter through the inline helpers (`rwmmio_tracepoint_enabled()`, `log_post_write_mmio()`, `log_read_mmio()`, `log_post_read_mmio()`, `__raw_readb()`, `__raw_readw()`, `__raw_readl()`, `__raw_readq()`...); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_64BIT`, `CONFIG_GENERIC_IOMAP`, `CONFIG_GENERIC_IOREMAP`, `CONFIG_HAS_IOPORT`, `CONFIG_HAS_IOPORT_MAP`, `CONFIG_MMU`, `CONFIG_TRACE_MMIO_ACCESS`. Architecture-provided symbols can short-circuit defaults through guards such as `CONFIG_GENERIC_IOMAP`, `CONFIG_MMU`, `IO_SPACE_LIMIT`, `PCI_IOBASE`, `inb`, `inb_p`, `inl`, `inl_p`. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<asm/page.h>`, `<linux/string.h>`, `<linux/sizes.h>`, `<linux/types.h>`, `<linux/instruction_pointer.h>`, `<asm-generic/iomap.h>`, `<asm/mmiowb.h>`, `<asm-generic/pci_iomap.h>`, `<linux/tracepoint-defs.h>`, `<linux/logic_pio.h>`, `<linux/pgtable.h>`.
- Configuration symbols: `CONFIG_64BIT`, `CONFIG_GENERIC_IOMAP`, `CONFIG_GENERIC_IOREMAP`, `CONFIG_HAS_IOPORT`, `CONFIG_HAS_IOPORT_MAP`, `CONFIG_MMU`, `CONFIG_TRACE_MMIO_ACCESS`.

## Integration Points
It integrates with driver I/O paths where address-space ordering, endian handling, and resource lifetime must match the architecture contract. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- I/O accessor changes can break device drivers through wrong ordering, address-space translation, endian conversion, or resource lifetime assumptions.
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.
- Many symbols are macro-selected, so include order and architecture override timing can silently change semantics without producing local compile errors.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_64BIT`, `CONFIG_GENERIC_IOMAP`, `CONFIG_GENERIC_IOREMAP`, `CONFIG_HAS_IOPORT`, `CONFIG_HAS_IOPORT_MAP`, `CONFIG_MMU` and 1 more.
- Driver probe tests, sparse address-space checking, and boot tests on platforms using generic I/O accessors are the practical signals.
