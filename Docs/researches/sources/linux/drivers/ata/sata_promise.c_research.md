# Research: sources/linux/drivers/ata/sata_promise.c

## Purpose

`sata_promise.c` is the libata low-level driver for several Promise SATA and mixed SATA/PATA controllers, including first-generation and second-generation TX2/TX4/TX4000 variants. The file bridges libata’s ATA/SCSI abstractions to Promise-specific MMIO registers, a packet-based command submission engine, hotplug controls, and reset/error-handling quirks. It supports both native SATA ports and optional legacy-style PATA ports that appear on some chips.

## Important APIs And Data Structures

- `struct pdc_port_priv` stores the per-port controller packet buffer and its DMA address. That packet is the central command submission object for Promise DMA and no-data operations.
- `struct pdc_host_priv` currently contains `hard_reset_lock`, which serializes port hard resets through a shared PCI control register.
- `pdc_common_ops`, `pdc_sata_ops`, `pdc_old_sata_ops`, and `pdc_pata_ops` define the libata operation tables for the different Promise chip/port variants.
- `pdc_common_port_start()` allocates libata BMDMA resources plus the 128-byte Promise packet buffer.
- `pdc_qc_prep()` prepares a command for hardware submission. It builds PRDs, emits Promise packet contents through the helpers in `sata_promise.h`, and routes ATAPI packet construction through `pdc_atapi_pkt()`.
- `pdc_qc_issue()` decides whether a command runs through the Promise packet engine or falls back to normal `ata_sff_qc_issue()`.
- `pdc_interrupt()` is the top-level interrupt handler. It reads hotplug status, clears sequence interrupt bits, maps them back to ports, and hands active commands to `pdc_host_intr()`.
- `pdc_sata_hardreset()`, `pdc_pata_softreset()`, `pdc_reset_port()`, and `pdc_error_handler()` implement Promise-specific recovery sequencing.

Important constant groups:

- Port flags such as `PDC_FLAG_GEN_II`, `PDC_FLAG_SATA_PATA`, and `PDC_FLAG_4_PORTS` shape per-board behavior.
- Error bits in `PDC_GLOBAL_CTL` and `PDC_FPDMA_CTLSTAT` drive runtime failure classification.
- The PCI ID table and `pdc_port_info[]` map hardware models onto port counts and operation tables.

## Control Flow

Probe and initialization flow:

1. `pdc_ata_init_one()` enables the PCI device, maps BAR 3, determines whether the board exposes 2 or 4 SATA ports and possibly an extra PATA port, and allocates an `ata_host` with matching `ata_port_info` entries.
2. It allocates `struct pdc_host_priv`, stores the MMIO table, computes each port’s ATA and SATA register windows, and calls `pdc_ata_setup_port()` to bind libata IO addresses.
3. `pdc_host_init()` performs adapter-wide setup: enables bus-master burst behavior, clears and configures hotplug registers, and on first-generation hardware also programs TBG and slew-rate tuning registers.
4. `ata_host_activate()` starts the libata host with `pdc_interrupt()` and the Promise SCSI host template.

Command submission flow:

1. `pdc_qc_prep()` inspects `qc->tf.protocol`.
2. ATA DMA and no-data commands build a Promise packet by calling `pdc_pkt_header()`, either `pdc_prep_lba28()` or `pdc_prep_lba48()`, and `pdc_pkt_footer()`. DMA requests also call `pdc_fill_sg()`, which splits scatter-gather entries at 64 KiB boundaries and works around an ASIC PRD bug by forcing a final short entry when needed.
3. ATAPI DMA and no-data commands are serialized through `pdc_atapi_pkt()`, which emits the ATAPI command preamble and embeds the CDB into the Promise packet.
4. `pdc_qc_issue()` sends eligible commands through `pdc_packet_start()`, which primes a sequence ID in host registers, stores it in the packet, and writes the packet DMA address to `PDC_PKT_SUBMIT`. Unsupported or legacy-style commands fall back to the standard SFF path.

Interrupt and completion flow:

1. `pdc_interrupt()` reads hotplug status for Gen II devices, clears hotplug bits, reads `PDC_INT_SEQMASK`, acknowledges asserted sequence interrupts, and iterates all ports.
2. If a port shows plug or unplug bits, the handler marks the port hotplugged and freezes it so libata EH can revalidate it.
3. If a sequence interrupt belongs to a live queued command, `pdc_host_intr()` checks `PDC_GLOBAL_CTL` for hardware errors. If error bits are present, `pdc_error_intr()` classifies them into `AC_ERR_*`, captures SATA SError when applicable, resets the port, and aborts libata work.
4. Otherwise, DMA and no-data commands wait for idle and complete through `ata_qc_complete()`.

Reset and recovery flow:

1. `pdc_reset_port()` toggles the per-port reset bit in `PDC_CTLSTAT`, optionally waits for packet phase exit on Gen II hardware, and for SATA Gen II ports also resets FPDMA bookkeeping and clears internal error records.
2. `pdc_sata_hardreset()` serializes access to the PCI hard-reset control byte with `hard_reset_lock`, toggles the per-port reset bit there, then performs a non-waiting `sata_std_hardreset()` because the hardware cannot reliably capture the first D2H Reg FIS after COMRESET.
3. `pdc_error_handler()` proactively resets the port if it is not already frozen and then delegates to `ata_sff_error_handler()`.
4. `pdc_post_internal_cmd()` resets the port after failed internal commands so the packet/DMA engine does not retain stale state.

## Dependencies

- Linux PCI, DMA, IRQ, and MMIO APIs: `pcim_enable_device()`, `pcim_iomap_regions()`, `dma_set_mask_and_coherent()`, `pci_set_master()`, `readl()/writel()/readb()/writeb()`.
- libata core and SFF helpers: `ata_host_alloc_pinfo()`, `ata_host_activate()`, `ata_bmdma_port_start()`, `ata_sff_qc_issue()`, `ata_sff_error_handler()`, `ata_port_abort()`, `ata_port_freeze()`, `ata_wait_idle()`, `ata_qc_complete()`.
- `sata_promise.h` provides the shared packet-format builders used for normal ATA commands.
- SCSI command opcodes are used to whitelist safe ATAPI DMA commands in `pdc_check_atapi_dma()`.

## Integration Points

- Upstream integration is through libata port-ops tables, which let the generic ATA core call into Promise-specific prepare, issue, reset, interrupt-clear, and cable-detect logic.
- Downstream integration is direct MMIO programming of Promise host, port, SATA PHY, and hotplug registers.
- Mixed SATA/PATA boards are modeled by adding extra `ata_port_info` entries at probe time when the flash-control register indicates that the auxiliary PATA port is present.
- The driver exposes hotplug and transport error information back to libata EH through `ata_eh_info`, `ata_ehi_hotplugged()`, and `AC_ERR_*` masks.

## Risks

- Hardware behavior is partly undocumented in public; the file explicitly notes NDA-only hardware information and contains “voodoo” initialization comments. That raises regression risk for cleanup or refactoring.
- Reset and hard-reset logic is brittle. Several paths exist only to work around the controller’s inability to observe the first post-reset FIS or to escape internal packet phases safely.
- The packet engine and the BMDMA fallback path coexist. Changes must preserve which protocols are packet-submitted and which still require legacy MMIO/SFF handling.
- PRD construction includes an ASIC-specific workaround and 64 KiB splitting. Any bug there can silently corrupt DMA transfers.
- Hotplug masking/unmasking is serialized through the host lock and depends on exact register-bit layout. Concurrency mistakes could lose plug events or wedge interrupt handling.

## Test/Build Signals

- The driver builds as a PCI libata low-level module and advertises itself through `module_pci_driver(pdc_ata_pci_driver)`.
- The in-file device table covers multiple Promise IDs, so build-only validation is weak; runtime confidence depends on testing across first-generation SATA, second-generation SATA, and mixed SATA/PATA boards.
- Useful runtime signals are kernel log lines from reset failures, DMA-mask setup, hotplug EH descriptions, and Promise error decoding in `pdc_error_intr()`.
- Important behavioral coverage includes LBA28 and LBA48 DMA, ATAPI DMA whitelist cases, PATA cable detection, hotplug on Gen II hardware, suspend-like internal command recovery, and both softreset and hardreset paths.
