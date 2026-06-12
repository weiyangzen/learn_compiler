# Research: sources/linux/include/linux/litex.h

## Purpose
Provides common accessors for LiteX control/status registers, including logical registers split across 32-bit physical subregisters.

## Important APIs/Data Structures
The header exports inline accessors `litex_write8`, `litex_write16`, `litex_write32`, `litex_write64`, `litex_read8`, `litex_read16`, `litex_read32`, and `litex_read64`. Internal helpers `_write_litex_subregister` and `_read_litex_subregister` enforce little-endian conversion around `writel`/`readl`.

## Control Flow
Narrow accesses write or read a single 32-bit subregister. A 64-bit write stores the high 32 bits at `reg` and the low 32 bits at `reg + 4`; 64-bit read reconstructs the value in the same order.

## Dependencies
Includes `linux/io.h` for MMIO accessors and endian conversion helpers.

## Integration Points
LiteX platform and device drivers use these functions when programming generated CSRs from kernel MMIO mappings.

## Risks
The 64-bit ordering is part of the LiteX CSR layout contract; using generic `readq`/`writeq` or reversing subregister order would break devices. Pointer arithmetic on `void __iomem *` assumes kernel extension support.

## Test/Build Signals
Build coverage comes from LiteX drivers. Hardware or emulator tests should verify byte/word/dword/qword CSR reads and writes, especially 64-bit registers split over adjacent subregisters.
