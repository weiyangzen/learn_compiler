# Research: sources/linux/drivers/ata/pata_icside.c

## Purpose
- Supports ICS IDE expansion cards on ARM systems, including version 5 and version 6 hardware variants.
- Adapts libata to a non-PCI expansion-card environment with custom interrupt control, optional EASI mapping, and IOMD-based scatter-gather DMA.

## Important APIs and Data Structures
- `struct portinfo` captures per-board command/control offsets and register spacing.
- `struct pata_icside_state` stores shared IRQ routing, DMA channel, per-port enable state, and computed DMA cycle timings.
- `struct pata_icside_info` is the probe-time assembly object used to choose board type, MMIO bases, port count, and IRQ/DMA capabilities.
- Key hooks are `pata_icside_set_dmamode()`, `pata_icside_bmdma_setup/start/stop/status()`, `pata_icside_postreset()`, `pata_icside_probe()`, and the v5/v6 IRQ helper tables.

## Control Flow
- Module init registers an `ecard_driver`; probe starts in `pata_icside_probe()`, which requests resources, identifies board type from signature bits, and dispatches to `pata_icside_register_v5()` or `pata_icside_register_v6()`.
- v5 registration creates a single-port mapping with simple interrupt control; v6 registration can expose two ports, configure IOC/EASI mapping, and initialize IOMD DMA with `icside_dma_init()`.
- `pata_icside_add_ports()` builds the libata host, marks it `ATA_HOST_SIMPLEX`, sets up per-port IO addresses, disables interrupts preemptively, and activates the host.
- DMA setup is fully custom: `pata_icside_set_dmamode()` converts libata timing requirements into one of several IOMD cycle classes, `pata_icside_bmdma_setup()` routes the shared DMA channel to the active port and programs the SG list, and start/stop manipulate the platform DMA engine instead of PCI BMDMA registers.
- `pata_icside_postreset()` can mark empty ports disabled and suppress spurious interrupts on floating v6 lines.

## Dependencies
- Depends on ARM expansion-card support, platform DMA APIs (`request_dma`, `set_dma_*`, `enable_dma`), and libata SFF/BMDMA abstractions.
- Uses machine-specific address mappers such as `ecardm_iomap()` and IRQ management through `ecard_setirq()`.

## Integration Points
- Integrates with libata through a customized `ata_port_operations` table, `ata_host_activate()`, and `ata_bmdma_interrupt`.
- Integrates with ARM expansion-card lifecycle through probe/remove/shutdown callbacks and expansion-card IRQ ops.
- DMA behavior is intentionally simplex and relies on shared IRQ semantics to serialize activity across both interfaces.

## Risks
- The driver assumes only one DMA channel exists per card and relies on higher-level serialization rather than enforcing it internally.
- Board identification and port enable behavior are hardware-specific; misclassification would map the wrong register layout.
- Interrupt masking on empty v6 ports is a correctness fix for floating lines, so regressions there would manifest as spurious IRQ storms.

## Test/Build Signals
- Successful build requires ARM expansion-card headers and platform DMA support to match this code path.
- Runtime signals include variant-specific probe logs, successful host activation, and DMA timing messages from `pata_icside_set_dmamode()`.
- There are no local tests; suspend/resume is not implemented, so validation is mostly probe, DMA transfer, and removal/shutdown behavior.
