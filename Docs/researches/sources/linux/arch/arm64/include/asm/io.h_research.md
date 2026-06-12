# Research: sources/linux/arch/arm64/include/asm/io.h

## Purpose
Implements the arm64 MMIO access layer: raw reads/writes, ordering barriers, write-combining copy helpers, ioremap variants, endianness-aware accessors, and protected-MMIO checks.

## Important APIs/Data Structures
- Functions and entry points: `__raw_writeb`, `__raw_writew`, `__raw_writel`, `__raw_writeq`, `__raw_readb`, `__raw_readw`, `__raw_readl`, `__raw_readq`, ....
- Important macros/constants: `__ASM_IO_H`, `__raw_writeb`, `__raw_writew`, `__raw_writel`, `__raw_writeq`, `__raw_readb`, `__raw_readw`, `__raw_readl`, `__raw_readq`, `__io_ar`, ....

## Control Flow
The header combines several flows. Raw accessors issue direct loads/stores, reads may be patched to acquire forms for errata, post-read barriers manufacture an ordering dependency, constant-size copy helpers emit contiguous store sequences for write combining, and ioremap helpers choose mapping attributes through hooks and wrappers.

## Dependencies
- Direct header dependencies: `<linux/types.h>`, `<linux/pgtable.h>`, `<asm/byteorder.h>`, `<asm/barrier.h>`, `<asm/memory.h>`, `<asm/early_ioremap.h>`, `<asm/alternative.h>`, `<asm/cpufeature.h>`, ....
- Delegates part of the contract to shared `asm-generic` infrastructure rather than reimplementing it locally.

## Integration Points
This is the arm64 backend for generic `readl`/`writel`-style access, PCI I/O space, firmware table mapping, and protected MMIO logic.

## Risks
MMIO ordering and attributes are hardware-facing contracts. Incorrect barriers or mappings can produce device corruption that looks like a driver bug elsewhere.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
