# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-io.h

## Purpose
This header centralizes low-level MMIO access helpers for DDBridge devices and links.

## Important APIs/Data Structures
It defines inline wrappers `ddblreadl`, `ddblwritel`, `ddbreadl`, `ddbwritel`, `ddbcpyto`, `ddbcpyfrom`, and `safe_ddbreadl`. The functions operate on `struct ddb` and `struct ddb_link` register bases.

## Control Flow
Most helpers directly call `readl`, `writel`, `memcpy_toio`, or `memcpy_fromio`. `safe_ddbreadl` performs a read, treats all-bits-set as a failed bus/register read, logs an error against the PCI device, and returns zero in that case.

## Dependencies
It depends on `<linux/io.h>` and `ddbridge.h` for device structures.

## Integration Points
All DDBridge implementation files use these helpers for register access. Core DMA, IRQ, flash, I2C, MCI, MAX, and SX8 paths all depend on consistent MMIO semantics here.

## Risks
`safe_ddbreadl` converts a failed read to zero, which can mask hardware absence if callers treat zero as a valid idle state. The link helpers do not apply link tags themselves; callers must choose addresses appropriate to the link register window.

## Test/Build Signals
Build validates inline use across the driver. Runtime indicators are absence of `ddbreadl failure` logs and correct behavior in paths that poll hardware status.
