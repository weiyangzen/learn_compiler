# Research: sources/linux/include/linux/fsl/netc_global.h

## Purpose
`netc_global.h` provides tiny MMIO read/write wrappers for NXP NETC global registers.

## Important APIs/Data Structures
The header defines `netc_read(void __iomem *reg)` returning `ioread32(reg)` and `netc_write(void __iomem *reg, u32 val)` calling `iowrite32(val, reg)`.

## Control Flow
Callers pass an MMIO register pointer to read or write a 32-bit value. There is no stateful control flow.

## Dependencies
It includes `linux/io.h` for MMIO accessors and uses `u32` plus `void __iomem *`.

## Integration Points
NETC drivers and shared NETC library code can use these wrappers to keep register access naming consistent.

## Risks
The wrappers always use native little-endian `ioread32`/`iowrite32`; hardware requiring different endianness would need different helpers. Callers must pass valid mapped MMIO addresses.

## Test/Build Signals
NETC driver builds and register read/write smoke tests are the main signals. Static analysis can confirm all callers pass `__iomem` pointers.
