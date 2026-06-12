# Research: sources/linux/drivers/ata/sata_mv.c

## Purpose

`sata_mv.c` is the Marvell SATA libata driver for a broad family of controllers spanning PCI, PCI-X, PCIe, and Marvell SoC-integrated SATA blocks. It supports three major hardware generations, optional port multipliers, NCQ, FIS-based switching on Gen IIE parts, interrupt coalescing, platform-device integration for Armada/Orion-style SoCs, and a large collection of silicon errata workarounds. The file is both transport glue and hardware policy engine: it allocates Marvell-specific DMA queues, chooses command issue style, configures EDMA vs BMDMA paths, applies PHY tuning and reset sequences, and translates hardware interrupt/error conditions into libata recovery actions.

## Important APIs And Data Structures

- `struct mv_host_priv` is the main controller descriptor. It stores hardware-generation flags, the selected `mv_hw_ops`, interrupt mask state, mapped register bases, optional clocks/PHY handles for SoC parts, saved PHY tuning values, and DMA pools for CRQB, CRPB, and SG memory.
- `struct mv_port_priv` is the per-port execution state: command-request and command-response queues, per-tag SG tables, queue indices, cached register values, EDMA/NCQ/FBS flags, and delayed error-handling state for PMP/FBS recovery.
- `struct mv_hw_ops` abstracts generation-specific operations such as PHY errata handling, LED enabling, preamp capture, host reset, flash reset, and bus reset.
- `mv5_ops`, `mv6_ops`, and `mv_iie_ops` are the key `ata_port_operations` tables for Gen I, Gen II, and Gen IIE hardware.
- `mv_port_info[]` binds chip classes to flags and operation tables. It is used by both PCI and platform probe paths.
- `mv_port_start()` allocates aligned DMA queue memory from pools and initializes cached register state.
- `mv_qc_prep()` and `mv_qc_prep_iie()` build Marvell EDMA request entries and SG tables for DMA and NCQ commands.
- `mv_qc_issue()` chooses between EDMA, BMDMA, and direct-FIS issue paths.
- `mv_interrupt()`, `mv_host_intr()`, `mv_port_intr()`, and `mv_err_intr()` implement the controller’s layered interrupt and error handling.

Supporting controller data formats:

- `struct mv_crqb` and `struct mv_crqb_iie` are command request queue entries for older and newer hardware.
- `struct mv_crpb` is the command response queue entry.
- `struct mv_sg` is the EDMA SG element.
- `struct mv_cached_regs` preserves slow or mode-sensitive register values across EDMA/BMDMA transitions.

## Control Flow

Probe and initialization flow:

1. PCI hosts enter through `mv_pci_init_one()`. Platform/SoC hosts enter through `mv_platform_probe()`.
2. Both paths allocate an `ata_host`, allocate and populate `mv_host_priv`, map registers, create DMA pools with `mv_create_dma_pools()`, and compute the active board index and port count.
3. `mv_init_host()` identifies the exact chip revision through `mv_chip_id()`, selects `mv_hw_ops`, sets the proper interrupt-cause and interrupt-mask registers for PCI/PCIe/SoC layout, disables global interrupts, reads existing PHY signal settings, performs generation-specific host reset, resets flash/bus state, enables LEDs, and initializes per-port libata IO windows with `mv_port_init()`.
4. It clears host-controller interrupt causes, unmasks host-level IRQs, enables only the global fault bit initially, and then programs interrupt coalescing according to the module parameters.
5. Host activation proceeds through `ata_host_activate()` with either `mv5_sht` or `mv6_sht`, depending on hardware generation.

Per-port bring-up flow:

1. `mv_port_start()` allocates the port-private structure.
2. It allocates CRQB, CRPB, and SG storage from DMA pools. Gen I shares one SG table across tags because it lacks NCQ; later chips allocate one SG table per command slot.
3. It snapshots mode-sensitive registers into `mv_cached_regs`, then calls `mv_edma_cfg(ap, 0, 0)` so the hardware starts in non-EDMA mode with consistent cache state.

Command preparation and issue flow:

1. `mv_qc_defer()` enforces serialization rules. Ports in delayed FBS/NCQ EH state reject new work, PIO work may take exclusive-link ownership, and only NCQ commands may share a port when EDMA+NCQ is active.
2. `mv_qc_prep()` or `mv_qc_prep_iie()` serializes DMA/NCQ taskfiles into CRQB entries and fills Marvell SG tables with `mv_fill_sg()`, including 64 KiB boundary splitting.
3. `mv_qc_issue()` chooses the execution path:
- ATA DMA and NCQ commands use EDMA unless the command is `ATA_CMD_DSM`, which falls back to BMDMA on hardware that supports it.
- PIO, no-data, ATAPI, and some READ LOG EXT recovery traffic stop EDMA, re-enable the right interrupt bits, select the correct PMP target, and use libata BMDMA/SFF issuance.
- Gen II READ LOG EXT after NCQ issues through `mv_qc_issue_fis()` because of errata around error-log retrieval.
4. `mv_start_edma()` ensures EDMA is configured for the right NCQ/FBS mode, loads queue pointers, clears stale interrupt causes, enables per-port IRQ bits, and starts the engine.

Interrupt and completion flow:

1. `mv_interrupt()` reads the top-level cause register, optionally masks all interrupts during MSI service, and dispatches either PCI fault handling or normal host-port interrupt processing.
2. `mv_host_intr()` acknowledges HC-level causes and walks ports, extracting per-port DONE/ERR bits from the packed main cause register.
3. `mv_port_intr()` processes response-queue completions first through `mv_process_crpb_entries()`. If delayed FBS recovery is in progress, it may re-enter `mv_handle_fbs_ncq_dev_err()` after draining completions.
4. Errors route into `mv_err_intr()`, which reads and clears SError, EDMA error cause, and on Gen IIE also FIS IRQ cause. It maps errors into libata EH actions, handles async notification without full reset when possible, distinguishes device-only vs transport/bus faults, and either aborts or freezes the port.
5. Non-EDMA ports use `ata_bmdma_port_intr()` if a command is active; otherwise `mv_unexpected_intr()` treats unsolicited device interrupts as EH-worthy faults.

Reset and special recovery flow:

- `mv_reset_channel()` performs the controller’s COMRESET-capable EDMA reset sequence, reprograms SATA_IFCFG speed policy, and reapplies PHY errata fixes.
- `mv_hardreset()` uses repeated `sata_link_hardreset()` attempts after channel reset and can force Gen II links down to 1.5 Gb/s after repeated `0x121` link-status failures.
- FIS-based switching error handling is split: `mv_handle_fbs_ncq_dev_err()` keeps EDMA alive long enough to drain surviving responses, marks failed PMPs, defers full EH until all affected links are known, and then freezes the port for PMP-specific recovery.

## Dependencies

- libata core, libata BMDMA/SFF helpers, PMP helpers, async notification helpers, and libata NCQ/SCSI queue-depth support.
- Linux PCI, platform, OF, common clock, generic PHY, mbus DRAM window, DMA pool, and PM APIs.
- The file is heavily conditioned by `CONFIG_PCI`, `CONFIG_PM_SLEEP`, and `CONFIG_OF`.

## Integration Points

- PCI integration is handled by `mv_pci_driver`; SoC integration is handled by `mv_platform_driver`, including optional device-tree compatibles `marvell,armada-370-sata` and `marvell,orion-sata`.
- libata integration spans generic ATA, NCQ, PMP, async notification, EH reset, and SCSI queue-depth management.
- Platform devices may provide optional clocks and per-port PHYs, which the driver powers on during probe and powers off during remove.
- Marvell-specific interrupt-coalescing knobs are exposed as module parameters `irq_coalescing_io_count` and `irq_coalescing_usecs`. PCI builds also expose `msi`.

## Risks

- The driver is large because it handles many silicon generations and board variants in one file. A “common” cleanup can easily break only one family.
- EDMA, BMDMA, FIS-based direct issue, PMP handling, and SoC integration all coexist. State transitions between those modes are the highest-risk area.
- The file contains numerous explicit errata workarounds for PHY, link speed, PCI-X behavior, READ LOG EXT, LED behavior, and Hotpoint BIOS data corruption warnings. Those are not incidental and cannot be simplified safely without hardware validation.
- Delayed EH for FBS+NCQ is subtle: the port may intentionally continue draining completions after a device error before finally freezing, which is counter to simpler “freeze immediately” intuition.
- Interrupt handling depends on packed bitfields and multi-level acknowledgement across main, HC, port, EDMA, SATA, and FIS status registers. Incorrect ack order can lose interrupts or strand completions.

## Test/Build Signals

- The file builds into both PCI and platform-driver configurations and has different active code depending on kernel config and runtime hardware.
- Runtime validation should cover at least one representative of Gen I, Gen II, Gen IIE, and SoC-integrated hardware, because their reset paths and feature sets differ.
- High-value scenarios are NCQ, port multiplier attachment, async notification, interrupt coalescing, suspend/resume, platform clock/PHY bring-up, MSI vs INTx, and error recovery after DMA, PMP, and hotplug events.
- Useful runtime observability comes from the many `dev_warn()`, `ata_port_warn()`, `ata_port_err()`, and diagnostic dump helpers, especially during PCI faults, EDMA-stop failures, hardreset retries, and FBS delayed-EH handling.
