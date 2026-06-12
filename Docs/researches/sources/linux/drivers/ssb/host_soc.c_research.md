# Research: sources/linux/drivers/ssb/host_soc.c

## Purpose
This file implements host operations for SSB buses directly mapped into SoC memory rather than accessed through PCI, PCMCIA, or SDIO.

## Important APIs/Data Structures
`ssb_host_soc_ops` is the `struct ssb_bus_ops` implementation for direct MMIO access. It provides byte, word, dword, and optional block read/write callbacks. `ssb_host_soc_get_invariants()` fills board information, SPROM data, and CardBus-slot state from BCM47xx NVRAM and SPROM fallback logic.

## Control Flow
MMIO accessors compute `bus->mmio + core_index * SSB_CORE_SIZE + offset` and perform the requested read or write. Block I/O helpers, when compiled, repeatedly access the same device register using raw accessors at the requested width. Invariants setup reads NVRAM `boardvendor`, `boardtype`, and `cardbus`, applies defaults or warnings on parse failures, and fills SPROM data through fallback logic.

## Dependencies
The file depends on direct I/O memory mapping by SSB core code, BCM47xx NVRAM, SSB core data structures, SPROM fallback helpers, and optional `CONFIG_SSB_BLOCKIO`.

## Integration Points
`main.c` uses these ops in `ssb_bus_host_soc_register()` for `SSB_BUSTYPE_SSB` buses. ChipCommon, EXTIF, MIPS, GPIO, and other core drivers then access registers through these bus ops.

## Risks
Direct MMIO assumes the base mapping covers all discovered cores at `SSB_CORE_SIZE` spacing. Block I/O helpers warn on unaligned counts but still depend on callers providing the correct register width. NVRAM parsing failures fall back silently for some fields, so wrong board data can affect later PCI, flash, or GPIO behavior.

## Test/Build Signals
Build with `CONFIG_SSB_HOST_SOC` and `CONFIG_BCM47XX_NVRAM`; include `CONFIG_SSB_BLOCKIO` for block paths. Runtime validation should cover byte/word/dword MMIO access, block access widths, NVRAM board vendor/type parsing, SPROM fallback population, CardBus flag handling, and successful native SSB bus registration.
