# Research: sources/linux/arch/s390/include/asm/io.h

## Purpose
Defines the s390 architecture view of MMIO and port-I/O, with special handling for PCI BAR access through the zPCI load/store mechanism rather than generic mapped I/O.

## Important APIs/data structures
Important entry points are `xlate_dev_mem_ptr()`, `unxlate_dev_mem_ptr()`, `ioremap_wc()`, `ioport_map()`, and the PCI-backed raw access aliases such as `__raw_readl`, `__raw_writel`, `memcpy_toio`, and `mmiowb`. The file redirects most MMIO primitives to helpers from `asm/pci_io.h` when `CONFIG_PCI` is enabled.

## Control flow
Generic device-memory translation uses arch hooks, while PCI I/O paths translate read/write/memcpy operations into zPCI request helpers. Port I/O is effectively unsupported here, returning `NULL` or no-op behavior for `ioport_map()`/`ioport_unmap()`.

## Dependencies
Depends on `asm/page.h`, `asm/pgtable.h`, `asm/pci_io.h`, and later `asm-generic/io.h`. The zPCI path is conditional on `CONFIG_PCI`.

## Integration points
This header is the central bridge between generic Linux I/O APIs and s390’s PCI implementation. Drivers that call standard MMIO helpers end up exercising these zPCI-specific translations on this architecture.

## Risks
s390 BAR spaces are not naturally disjoint, so the comments explicitly note that generic `pci_iomap` semantics are insufficient. Using the wrong path or assuming x86-like MMIO behavior can produce accesses to the wrong function or broken ordering.

## Test/build signals
Signals include successful driver builds against generic I/O helpers and runtime PCI device access through mapped BARs. Regressions would show up as device communication failures, especially on memcpy-style MMIO paths.
