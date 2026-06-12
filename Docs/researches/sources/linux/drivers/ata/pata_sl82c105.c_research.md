# Research: sources/linux/drivers/ata/pata_sl82c105.c

## Purpose
This file supports the SL82C105 / Winbond 553 PATA controller. Its main complexity is that PIO and DMA share timing registers and the DMA engine has errata requiring resets around every DMA use, plus host-wide command serialization.

## Important APIs/data structures
- `sl82c105_pre_reset()`: checks per-port enable bits before generic prereset.
- `sl82c105_configure_piomode()` / `sl82c105_set_piomode()`: write shared timing registers for PIO defaults.
- `sl82c105_configure_dmamode()`: loads DMA-specific timing into the same shared registers.
- `sl82c105_reset_engine()`: toggles a chip test bit in PCI config register `0x7E` to recover the DMA engine per errata guidance.
- `sl82c105_bmdma_start()` / `sl82c105_bmdma_stop()`: reset engine, swap shared timings to DMA for transfer start, then restore PIO timings after completion.
- `sl82c105_qc_defer()`: serializes across both channels due to the reset bug.
- `sl82c105_sff_irq_check()`: checks interrupt state through controller bits in PCI config register `0x40`.
- `sl82c105_bridge_revision()`: locates function 0 ISA bridge revision to decide whether DMA is safe.
- `sl82c105_fixup()`: forces controller port-enable/16-bit flags.

## Control flow
`sl82c105_init_one()` enables the PCI device, finds the companion bridge revision, selects either a DMA-capable or PIO-only `ata_port_info`, runs `sl82c105_fixup()`, and registers through `ata_pci_bmdma_init_one()`. At runtime, libata uses the PIO setup callback as the steady-state configuration, while `sl82c105_bmdma_start()` and `sl82c105_bmdma_stop()` temporarily switch shared timing registers for DMA transfers and always reset the engine around the operation. `sl82c105_qc_defer()` prevents cross-channel overlap. Resume replays the fixup before resuming the ATA host.

## Dependencies
- PCI config access and bridge lookup via `pci_get_slot()`.
- libata BMDMA helpers and generic SFF prereset.
- Standard ATA host resume and suspend helpers.

## Integration points
- Registered as PCI driver `pata_sl82c105` for `PCI_DEVICE_ID_WINBOND_82C105`.
- Integrates with libata via `sl82c105_port_ops`.
- Uses generic `ata_pci_remove_one`, suspend, and a custom resume hook.
- DMA capability is gated by external bridge revision rather than the IDE function alone.

## Risks
- Shared timing registers mean correctness depends on every DMA path restoring PIO timings.
- The driver assumes `bmdma_stop()` is always paired with `bmdma_start()`; the comment explicitly calls that out as an assumption.
- Host-wide serialization sacrifices parallelism and indicates fragile hardware behavior.
- If the bridge cannot be found or is an early revision, DMA is disabled entirely.

## Test/build signals
- Probe emits warnings for missing or too-early bridge revisions, giving runtime diagnostics.
- Capability profiles are split between PIO-only and `ATA_MWDMA2`.
- PM path includes explicit fixup replay on resume.
