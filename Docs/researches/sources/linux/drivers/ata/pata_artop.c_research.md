# Research: sources/linux/drivers/ata/pata_artop.c

## Purpose
`pata_artop.c` handles several ARTOP/Acard PCI PATA controller families with different timing register layouts and UDMA ceilings. It programs PIO/MWDMA/UDMA timing values, performs model-specific fixups, and serializes command issue on the older 6210 where both channels cannot run independently.

## Important APIs and data structures
- `artop62x0_pre_reset()` checks per-port enable bits before standard SFF reset.
- `artop6210_load_piomode()` / `artop6260_load_piomode()` encode the two major timing-register layouts.
- `artop6210_set_piomode()` / `artop6260_set_piomode()` clear UDMA state when only PIO timing should remain.
- `artop6210_set_dmamode()` / `artop6260_set_dmamode()` load matching PIO timing and then set UDMA bits if needed.
- `artop6210_qc_defer()` forces host-wide serialization by deferring commands when the other channel is active.
- `atp8xx_fixup()` applies board-specific BIOS cleanup for certain device IDs.

## Control flow
1. `artop_init_one()` enables the device, chooses one `ata_port_info` based on device family and a runtime test for faster 628x timing, applies `atp8xx_fixup()`, and registers the host with `ata_pci_bmdma_init_one()`.
2. Reset starts with `artop62x0_pre_reset()` so disabled odd-numbered variants are filtered before libata probing.
3. Mode selection uses family-specific PIO helpers and the DMA helpers that also backfill PIO timings suitable for MWDMA/UDMA.
4. On 6210, queued command dispatch first passes through `artop6210_qc_defer()` so only one port runs at a time.
5. Resume replays the same PCI fixups through `atp8xx_reinit_one()`.

## Dependencies
The driver depends on PCI config-space programming, libata BMDMA registration, and generic timing/mode infrastructure. It does not own custom DMA engines; it inherits from `ata_bmdma_port_ops`.

## Integration points
The source integrates device-ID-based capability selection, a small runtime hardware probe for 628x fast mode, and generic ATA PCI suspend/resume. Macintosh-related fixups and latency programming show that the driver expects firmware state to be unreliable on some boards.

## Risks
Clock handling is intentionally incomplete; the global `clock` variable is hardcoded rather than dynamically measured, so timing tables assume one of two static cases. Older 6210 hardware also requires command serialization, so removing or bypassing `qc_defer` would be risky. BIOS cleanup in `atp8xx_fixup()` suggests fragile initial hardware state.

## Test/build signals
Build signals include distinct port-ops tables for each family, PM resume support, and bounded debug via libata logs. Validation should emphasize 6210 serialization, cable detect on 6260+, 628x fast-mode detection, and post-resume timing correctness.
