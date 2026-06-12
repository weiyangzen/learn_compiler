# Research: sources/linux/drivers/ata/pdc_adma.c

## Purpose
This file implements support for a Pacific Digital Corporation ADMA controller. It uses the controller's packet-based ADMA engine for ATA DMA commands while falling back to taskfile/MMIO operation for non-DMA traffic and explicitly rejects ATAPI DMA support.

## Important APIs/data structures
- `struct adma_port_priv`: holds a coherent command packet buffer, its DMA address, and a small controller state machine (`idle`, `pkt`, `mmio`).
- Packet/descriptor builders: `adma_fill_sg()` and `adma_qc_prep()` create the controller packet format, taskfile register stream, and PRD chain.
- Engine management: `adma_reset_engine()`, `adma_reinit_engine()`, `adma_enter_reg_mode()`, `adma_freeze()`, and `adma_thaw()`.
- `adma_qc_issue()`: chooses packet-mode ADMA for `ATA_PROT_DMA` and legacy SFF MMIO issuance for everything else.
- Interrupt handlers `adma_intr_pkt()` and `adma_intr_mmio()` process ADMA completion vs taskfile completion paths.
- `adma_port_start()` allocates coherent packet memory and initializes the engine.
- `adma_host_init()` locks the adapter into `aGO` operation and resets each port.

## Control flow
`adma_ata_init_one()` allocates an ATA host, enables and maps BAR4 MMIO, configures a 32-bit DMA mask, initializes per-port ATA register windows, calls `adma_host_init()`, and activates the host. Per-port startup allocates `struct adma_port_priv`, a coherent packet buffer, and reinitializes the engine. For DMA commands, `adma_qc_prep()` encodes the taskfile and SG list into the controller packet, and `adma_qc_issue()` sets the state to packet mode and kicks the ADMA engine. Non-DMA protocols use `ata_sff_qc_issue()` with the port state switched to MMIO mode. `adma_intr()` runs both completion paths under the host lock and either completes the command or freezes/aborts the port based on packet or ATA status bits.

## Dependencies
- PCI MMIO mapping and 32-bit DMA capability.
- libata SFF core rather than BMDMA helpers.
- Coherent DMA memory allocation via `dmam_alloc_coherent()`.
- ATA protocol classification helpers such as `ata_is_dma()` and taskfile error handling helpers.

## Integration points
- Registered as PCI driver `pdc_adma` for `PCI_VDEVICE(PDC, 0x1841)`.
- Uses `ata_host_activate()` directly with a custom IRQ handler instead of generic PCI-BMDMA registration.
- Exposes `ATA_FLAG_PIO_POLLING` and `ATA_PIO4_ONLY` with `ATA_UDMA4` for the supported board profile.
- `check_atapi_dma()` always rejects ATAPI DMA, forcing PIO-based handling elsewhere.

## Risks
- ATAPI DMA is intentionally unsupported and `ATAPI_PROT_DMA` is treated as a `BUG()` in `adma_qc_issue()`.
- The driver manages two separate completion models, so state desynchronization between `pkt` and `mmio` paths is a risk.
- Packet layout is handwritten into a raw byte buffer; alignment or format mistakes would be difficult to debug.
- Several error paths freeze or abort the port based on compact status heuristics rather than richer controller diagnostics.

## Test/build signals
- Custom MMIO host activation and coherent DMA allocation are core integration signals.
- SCSI template advertises `LIBATA_MAX_PRD` and a full 32-bit DMA boundary.
- The source comments explicitly mark ATAPI DMA as a TODO, signaling known functional limits.
