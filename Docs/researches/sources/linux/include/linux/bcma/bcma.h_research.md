# Research: sources/linux/include/linux/bcma/bcma.h

## Purpose
This header defines the main Broadcom AMBA bus interface, including core IDs, host abstractions, device/driver binding, bus state, register access helpers, and common core lifecycle APIs.

## Important APIs/Data Structures
Important structures include `bcma_chipinfo`, `bcma_boardinfo`, `bcma_host_ops`, `bcma_device`, `bcma_driver`, and `bcma_bus`. The file enumerates host types, clock modes, manufacturers, core IDs, chip IDs, package IDs, and board types. APIs include driver registration macros, SPROM fallback registration, read/write helpers, mask/set helpers, core lookup, PCI host hooks, core enable/disable, clock mode and PLL control, DMA translation, and IRQ lookup.

## Control Flow
Host code supplies `bcma_host_ops`, enumerates cores into a `bcma_bus`, and registers `bcma_device` instances. Drivers register a `bcma_driver` with an ID table, then operate on cores using bus-provided register accessors and lifecycle helpers.

## Dependencies
It depends on PCI, module device tables, BCMA subdriver headers, SSB SPROM sharing, and BCMA register definitions.

## Integration Points
Wireless, Ethernet, PCIe, MIPS/ARM SoC, ChipCommon, GMAC, and platform bus code all share these definitions.

## Risks
Risks include wrong core ID matching, host operation mismatch, direct register access before mapping, incorrect DMA translation, and stubbed PCI host behavior in non-PCI configs.

## Test/Build Signals
Signals include successful BCMA bus enumeration, driver probe/remove callbacks, core enable/disable behavior, register read/write sanity, and builds across PCI, SoC, and block-I/O configurations.
