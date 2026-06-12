# Research: sources/linux/drivers/parisc/dino.c

## Purpose
`dino.c` implements the PA-RISC Dino/Cujo GSC-to-PCI bridge driver. It provides PCI config-space and I/O-port accessors, manages Dino local interrupt inputs, initializes card-mode and bridge-mode hardware, performs PCI bus fixups and resource setup, handles platform quirks, and creates root PCI buses for devices behind Dino/Cujo.

## Important APIs and Data Structures
- `struct dino_device` embeds `struct pci_hba_data`, a spinlock for config/port serialization, interrupt mask state, a GSC IRQ descriptor, and a local-to-global IRQ map.
- PCI accessors: `dino_cfg_read()`, `dino_cfg_write()`, `dino_cfg_ops`, generated `dino_in*()`/`dino_out*()` port accessors, and `dino_port_ops`.
- IRQ helpers: `dino_mask_irq()`, `dino_unmask_irq()`, `dino_set_affinity_irq()` under SMP, `dino_isr()`, `dino_assign_irq()`, and `dino_choose_irq()`.
- PCI setup helpers: `dino_card_init()`, `dino_bridge_init()`, `dino_common_init()`, `dino_card_setup()`, `dino_card_fixup()`, and `dino_fixup_bus()`.
- Probe/registration: `dino_probe()`, `dino_tbl`, `dino_driver`, and `arch_initcall(dino_init)`.

## Control Flow
- Probe identifies card-mode Dino, bridge-mode Dino, or Cujo from PA-RISC IDs, warns about known hardware errata, reserves and maps MMIO space, allocates `dino_device`, attaches any CCIO IOMMU, runs card or bridge initialization, performs common IRQ/I/O-port setup, and creates/scans a PCI root bus.
- Config reads/writes serialize on `dinosaur_pen`, write the encoded bus/devfn/register token to `DINO_PCI_ADDR`, and access `DINO_CONFIG_DATA`. Writes first perform a harmless vendor/product read to avoid Dino address stepping.
- Port I/O similarly serializes, writes the I/O port address to `DINO_PCI_ADDR`, and accesses `DINO_IO_DATA`.
- Interrupt setup allocates one processor-facing GSC IRQ, writes the external interrupt message to `DINO_IAR0`, maps each local Dino input to a Linux IRQ, and uses `dino_isr()` to read/ack IRR0 then dispatch local bits through `generic_handle_irq()`. ILR polling emulates level-triggered behavior for shared PCI IRQs.
- Card-mode setup claims an 8 MiB LMMIO window through CCIO/resource helpers, programs `DINO_IO_ADDR_EN`, fixes latency/cacheline registers, and computes device interrupt lines.
- Bridge-mode setup reads firmware-enabled address windows from `DINO_IO_ADDR_EN`, converts them into Linux resources, and requests them through CCIO.
- PCI bus fixup handles card-mode limitations, bridge resource alignment, ROM resource disabling, IRQ assignment, PCI-PCI bridge initialization, and selected device quirks.

## Dependencies
- PA-RISC GSC, PDC, hardware, I/O, and IOMMU helpers.
- PCI core APIs, resource management, IRQ core, spinlocks, delay functions, and optional Tulip/CardBus fixups.
- CCIO integration through `ccio_get_iommu()`, `ccio_allocate_resource()`, `ccio_request_resource()`, and `ccio_cujo20_fixup()` when available.

## Integration Points
- Built when `CONFIG_GSC_DINO` is enabled and registered before generic PCI init via `arch_initcall`.
- Sets global `pci_bios` to `dino_bios_ops` and `pci_port` to `dino_port_ops` for PA-RISC PCI scanning.
- Provides root buses through `pci_create_root_bus()`, then uses `pci_scan_child_bus()`, `pci_bus_assign_resources()`, and `pci_bus_add_devices()`.
- Child GSC devices behind built-in Dino/Cujo receive IRQs via `gsc_fixup_irqs()`.
- CCIO resource routing is used for Dino MMIO windows on systems with a parent IOC.

## Risks
- `dino_current_bus` is a global counter and the file notes scanning must remain single-threaded.
- IRQ behavior is hardware-specific and includes broadcast EIR warnings for SMP; affinity only updates IAR0 and depends on GSC IRQ helpers.
- Card-mode Dino does not support PCI-PCI bridges and explicitly panics if one is found.
- MMIO programming for card-mode devices is limited; comments state Linux drivers can only use card-mode Dino when I/O port BARs are configured.
- Resource and IRQ fixups rely on firmware conventions and hardcoded mappings; unknown devices can receive wrong or no IRQs.
- Probe failure paths after allocation/mapping/requesting resources are not fully unwound.

## Test and Build Signals
- Build with `CONFIG_GSC_DINO`; optional paths vary with `CONFIG_IOMMU_CCIO`, `CONFIG_SMP`, and `CONFIG_TULIP`.
- Boot logs should report Dino or Cujo version and address, plus known errata warnings on affected hardware.
- Runtime validation includes successful PCI config reads/writes, I/O port access, IRQ delivery for PCI devices, root bus scan completion, and assigned resources under `/proc/iomem`.
- Regression cases should cover card-mode versus bridge-mode initialization, Cujo 2.0 workaround, unassigned IRQ repair, shared level-triggered interrupt behavior, and failed root-bus creation.
