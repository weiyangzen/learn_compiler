# Research: sources/linux/drivers/ata/pata_ns87415.c

## Purpose
- Implements libata support for the National Semiconductor NS87415 and related NS87560/SUPERIO variants.
- Handles a fairly generic MWDMA-capable controller that nevertheless needs explicit timing flips between PIO and DMA modes plus several errata workarounds.

## Important APIs and Data Structures
- `ns87415_set_mode()` is the central timing routine; it computes PIO-derived timing values, writes per-device timing words, and toggles the shared IORDY/DMA control bits only after controller write buffers drain.
- `ns87415_bmdma_setup()`, `ns87415_bmdma_start()`, `ns87415_bmdma_stop()`, and `ns87415_irq_clear()` wrap generic DMA flow with chip-specific errata handling.
- `ns87415_check_atapi_dma()` currently disables ATAPI DMA entirely.
- Under `CONFIG_SUPERIO`, helper functions `ns87560_read_buggy()`, `ns87560_check_status()`, `ns87560_tf_read()`, and `ns87560_bmdma_status()` work around buggy register reads on the embedded 87560 variant.

## Control Flow
- `ns87415_init_one()` enables the PCI device, applies `ns87415_fixup()` to restore expected sector and 8-bit timing defaults, chooses the normal or SuperIO-flavored port-ops table, and delegates host creation to `ata_pci_bmdma_init_one()`.
- PIO mode changes call `ns87415_set_piomode()`, which is just a wrapper around the generic mode setter.
- On each DMA command, `ns87415_bmdma_setup()` loads the PRD address and direction bits using the controller’s unusual command-register erratum, `ns87415_bmdma_start()` switches timings into DMA mode before the burst, and `ns87415_bmdma_stop()` restores PIO timing afterward.
- Resume reruns `ns87415_fixup()` before resuming the libata host.

## Dependencies
- Depends on PCI config-space access, libata BMDMA helpers, and optional PARISC SuperIO support under `CONFIG_SUPERIO`.
- Uses generic ATA timing computation rather than static timing tables.

## Integration Points
- Integrates with libata through `ATA_BMDMA_SHT(DRV_NAME)`, a custom `ata_port_operations` table, and generic PCI probe/remove/PM helpers.
- The SuperIO specialization plugs into libata by overriding only status/taskfile-reading hooks while inheriting the rest of the NS87415 behavior.

## Risks
- Timing must switch between PIO and DMA modes because the hardware does not keep separate banks; failures here can create data corruption or hung commands.
- Errata handling is pervasive: IRQ clear behavior, DMA setup register semantics, and buggy status reads on 87560 all depend on preserving chip-specific quirks.
- ATAPI DMA is intentionally disabled, which avoids risk but also means behavior diverges from superficially similar generic BMDMA controllers.

## Test/Build Signals
- Build coverage should include both the baseline NS87415 path and the optional `CONFIG_SUPERIO` workaround path.
- Runtime signals are successful probe after `ns87415_fixup()`, stable DMA transfers with timing restoration, and correct status polling on 87560 systems.
- There are no selftests; meaningful validation requires exercising both PIO and DMA transitions because that is where most of the hardware-specific logic lives.
