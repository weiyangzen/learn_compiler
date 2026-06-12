# Research: sources/linux/drivers/scsi/pm8001/pm8001_chips.h

## Purpose
`pm8001_chips.h` provides small inline register access helpers for PMC-Sierra/PM8001 SAS/SATA host adapters. It centralizes 32-bit memory and BAR register reads/writes plus a PCI BAR offset-to-index mapper.

## Important APIs/Data Structures
- `pm8001_read_32()` and `pm8001_write_32()` perform raw 32-bit reads/writes through CPU pointers.
- `pm8001_cr32()` and `pm8001_cw32()` access controller BAR memory through `pm8001_hba_info.io_mem[bar].memvirtaddr`.
- `pm8001_mr32()` and `pm8001_mw32()` read/write arbitrary `void __iomem *` MMIO bases.
- `get_pci_bar_index()` maps PCI BAR register offsets `0x18`, `0x1C`, `0x20`, and `0x24` to internal BAR indexes.

## Control Flow
All helpers are direct inline accessors. `get_pci_bar_index()` is the only branch, returning BAR index 1 for BAR1/BAR2 config offsets, 2 for `0x20`, 3 for `0x24`, and 0 by default.

## Dependencies
The header depends on the PM8001 host structure definition from other PM8001 headers and Linux MMIO helpers `readl()`/`writel()`. It assumes 32-bit register access semantics.

## Integration Points
PM8001 implementation files include this header to read and write chip registers through mapped BARs. The Makefile in the same directory builds those consumers into `pm80xx.o`.

## Risks
- `pm8001_read_32()` and `pm8001_write_32()` use raw pointer dereference rather than `readl()`/`writel()`, which may be inappropriate for true MMIO addresses.
- `pm8001_write_32()` performs arithmetic on `void *`, relying on compiler extension behavior common in kernel builds.
- Incorrect BAR offset mapping would direct register accesses to the wrong mapped region.

## Test/Build Signals
Build success requires `struct pm8001_hba_info` and its `io_mem` layout to be visible before use. Runtime validation is indirect through successful chip initialization, register access, and no MMIO fault or endian/order-related malfunction.
