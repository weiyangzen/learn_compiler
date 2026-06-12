# Research: sources/linux/arch/alpha/kernel/core_tsunami.c

## Purpose
This file provides Alpha Tsunami/Typhoon core-logic support for PCI configuration access, DMA translation window setup, hose discovery, platform I/O mapping helpers, and Tsunami-specific machine-check cleanup. It is the chipset bring-up layer that turns raw Pchip/Cchip register blocks into Linux `pci_controller` instances.

## Important APIs/Data Structures
- `saved_config[2]`: snapshots SRM-programmed window registers so reboot/shutdown paths can restore firmware expectations.
- `mk_conf_addr()`: composes type-1 PCI config-space addresses from `pci_bus`, `devfn`, and register offset.
- `tsunami_read_config()` / `tsunami_write_config()`: `pci_ops` callbacks for config-space accesses.
- `tsunami_pci_tbi()`: invalidates Tsunami PCI TLB entries, using full or selective flush based on the DMA span.
- `tsunami_init_one_pchip()`: allocates a `pci_controller`, fills resource ranges, builds IOMMU arenas, and programs Pchip DMA windows.
- `tsunami_ioportmap()` / `tsunami_ioremap()`: chipset-specific mapping helpers exported on non-generic builds.
- `tsunami_machine_check()`: clears Tsunami PCI error state and forwards reporting to generic Alpha machine-check handling.

## Control Flow
Boot-time initialization runs through `tsunami_init_arch()`: widen `ioport_resource`, initialize Pchip 0, conditionally initialize Pchip 1 based on `TSUNAMI_cchip->csc`, then locate the VGA hose. Each Pchip path allocates hose/resources, snapshots existing SRM window registers, creates ISA and PCI scatter-gather arenas, programs three active DMA windows plus a disabled fourth, enables the monster window, and flushes the PCI TLB. Runtime config-space reads/writes flow through `tsunami_pci_ops`. Shutdown/reboot uses `tsunami_kill_arch()` to restore saved firmware window values. Machine checks perform barriers, drain, clear per-Pchip error CSRs, release the machine-check summary, and call `process_mcheck_info()`.

## Dependencies
- Hardware definitions from `<asm/core_tsunami.h>` and `<asm/io.h>`.
- PCI/hose allocation helpers from `"pci_impl.h"` and `"proto.h"`: `alloc_pci_controller()`, `alloc_resource()`, `iommu_arena_new()`, `size_for_memory()`, `find_console_vga_hose()`.
- Alpha machine-check helpers from `<asm/smp.h>` / `"proto.h"`: `mcheck_expected()`, `mcheck_taken()`, `process_mcheck_info()`.
- Global DMA mapping state via `__direct_map_base` and `__direct_map_size`.

## Integration Points
- Publishes `tsunami_pci_ops`, consumed by the Alpha machine vector.
- Feeds the common PCI layer by constructing `pci_controller` objects and registering hose IO/MEM resources.
- Shares `pci_isa_hose` with generic PCI and legacy I/O code.
- Exports `tsunami_ioportmap` and `tsunami_ioremap` for modules or generic wrappers on non-generic kernels.
- Relies on `irq_alpha.c`/platform interrupt setup indirectly through `process_mcheck_info()` and the machine vector.

## Risks
- Register programming is highly order-sensitive; the file explicitly relies on repeated `mb()` barriers and read-backs.
- The config-space path assumes serialized callers and has no local locking.
- DMA window sizing and direct-map bounds are chipset-specific; incorrect values would cause silent DMA corruption.
- Shutdown restore only writes saved window state; if Linux mutated other Tsunami registers that firmware expects, that state is not restored here.
- The optional NXM probing path intentionally provokes machine checks and depends on fragile expectations around early handler installation.

## Test/Build Signals
- Build signals: defines `struct pci_ops tsunami_pci_ops`, exports mapping helpers, and references many Tsunami register macros; compilation validates Alpha/Tsunami header compatibility.
- Runtime signals: boot logs for failed IO/MEM resource reservation, optional NXM probe prints, and machine-check reports tagged `"TSUNAMI"`.
- No file-local tests exist; practical validation comes from successful PCI enumeration, working DMA windows, and clean reboot back to SRM.
