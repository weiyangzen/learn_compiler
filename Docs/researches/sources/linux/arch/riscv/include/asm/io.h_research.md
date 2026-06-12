# Research: sources/linux/arch/riscv/include/asm/io.h

## Purpose
This header provides MMIO and low-level device access for the RISC-V Linux port, with its visible interface centered on `_ASM_RISCV_IO_H`, `IO_SPACE_LIMIT`, `PCI_IOBASE`, `ioremap_wc`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `_ASM_RISCV_IO_H`, `IO_SPACE_LIMIT`, `PCI_IOBASE`, `ioremap_wc`, `__io_pbr`, `__io_par`, `__io_pbw`, `__io_paw`, `__io_reads_ins`, `__io_writes_outs`, `readsb`, `readsw`.
- The interface is largely injected into includers through `static inline` helpers rather than exported out-of-line functions.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  _ASM_RISCV_IO_H, ifdef  CONFIG_MMU, ifdef  CONFIG_64BIT, ifdef  CONFIG_MMU.

## Dependencies
- Direct includes: `linux/types.h`, `linux/pgtable.h`, `asm/mmiowb.h`, `asm/early_ioremap.h`, `asm/mmio.h`, `asm-generic/io.h`.
- Important build-time gates: `CONFIG_MMU`, `CONFIG_64BIT`.

## Integration Points
Integration happens through neighbor headers such as `linux/types.h`, `linux/pgtable.h`, `asm/mmiowb.h`, `asm/early_ioremap.h`, `asm/mmio.h`; macro-based inclusion sites using `_ASM_RISCV_IO_H`, `IO_SPACE_LIMIT`, `PCI_IOBASE`, `ioremap_wc`, `__io_pbr`. In practice this places the file inside the RISC-V MMIO and low-level device access layer.

## Risks
- Explicit 32-bit versus 64-bit splits create an ABI-width regression risk when types, encodings, or pointer-sized constants change.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_MMU`, `CONFIG_64BIT`, so cross-config architecture builds matter here.
- Runtime signal: driver bring-up, cache-maintenance behavior, and ordering-sensitive I/O accesses are where regressions usually surface.
