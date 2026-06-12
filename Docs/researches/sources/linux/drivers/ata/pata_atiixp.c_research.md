# Research: sources/linux/drivers/ata/pata_atiixp.c

## Purpose
`pata_atiixp.c` drives ATI/AMD IXP IDE controllers with per-device PIO, MWDMA, and UDMA programming plus a small set of cable-detect quirks. It also customizes BMDMA start/stop so the controller's UDMA control register matches the active command type.

## Important APIs and data structures
- `attixp_cable_override_dmi_table` captures a board with onboard PATA-to-SATA conversion that invalidates raw cable detection.
- `atiixp_prereset()` checks port-enable bits in PCI config space.
- `atiixp_set_pio_timing()` is the shared helper used by both PIO and DMA setup paths.
- `atiixp_set_dmamode()` writes either UDMA or MWDMA timing data and may force a matching PIO timing.
- `atiixp_bmdma_start()` and `atiixp_bmdma_stop()` toggle bits in `ATIIXP_IDE_UDMA_CONTROL` around each DMA transfer.
- `atiixp_port_ops` overrides `qc_prep` with `ata_bmdma_dumb_qc_prep`, reflecting controller DMA descriptor limitations.

## Control flow
1. `atiixp_init_one()` builds one `ata_port_info`, disables the secondary port for SB600/IXP600 hardware, and registers the controller via `ata_pci_bmdma_init_one()`.
2. Reset first checks whether the chosen channel is enabled using `atiixp_prereset()`.
3. PIO and DMA mode setup execute under `atiixp_lock` to serialize PCI config writes across channels.
4. DMA execution starts with `atiixp_bmdma_start()`, which programs the UDMA enable bit for the currently addressed device before generic BMDMA start.
5. On completion, `atiixp_bmdma_stop()` clears the same bit and then falls back to generic BMDMA stop handling.

## Dependencies
The file depends on PCI config-space access, DMI quirks, libata BMDMA infrastructure, and standard ATA mode/timing constants. It uses `ATA_BASE_SHT` with dumb PRD preparation instead of the default BMDMA template.

## Integration points
Integration is mainly with generic ATA PCI enumeration and libata's per-command DMA hooks. The driver also exposes a hardware-topology quirk by replacing the secondary port with `ata_dummy_port_info` on one controller generation.

## Risks
The controller needs both timing registers and the UDMA control register to stay in sync, so races or missing lock coverage would be damaging. Cable detection is partly heuristic, and wrong results could expose too-fast UDMA on 40-wire setups. The use of `ata_bmdma_dumb_qc_prep` suggests the DMA engine is less capable than normal libata assumptions.

## Test/build signals
The source has clear PM integration, per-command DMA hooks, and warning-free straightforward probe logic. Validation should focus on SB600 single-port behavior, DMI cable override, MWDMA versus UDMA transitions, and data integrity across repeated DMA start/stop cycles.
