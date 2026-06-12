# Research: sources/linux/drivers/ata/pata_hpt3x3.c

## Purpose
- Provides libata support for the older HighPoint HPT343/HPT363 family.
- Keeps the implementation intentionally small by using BAR4-relative register access and only layering on the chip-specific timing and DMA errata handling needed by these parts.

## Important APIs and Data Structures
- `hpt3x3_set_piomode()` and optional `hpt3x3_set_dmamode()` program timing selectors in PCI config registers `0x44` and `0x48`.
- `hpt3x3_freeze()` and `hpt3x3_bmdma_setup()` implement DMA-specific workarounds for chip hangs and stale error bits.
- `hpt3x3_port_ops` inherits from `ata_bmdma_port_ops` and conditionally enables DMA hooks under `CONFIG_PATA_HPT3X3_DMA`.

## Control Flow
- PCI probe enters `hpt3x3_init_one()`, which initializes chipset-global registers, allocates a two-port libata host, maps BAR4, and builds command/control/BMDMA addresses from fixed offsets.
- PIO setup always runs through `hpt3x3_set_piomode()`, which clears DMA-mode bits and writes a simple per-device timing number.
- If DMA support is enabled at build time, DMA setup writes the same timing slot plus either the UDMA or MWDMA selector bit, `hpt3x3_bmdma_setup()` clears software-visible error/interrupt bits, and `hpt3x3_freeze()` stops DMA before libata freeze logic touches control registers.
- Resume uses `hpt3x3_reinit_one()` to restore PCI state, rerun chipset init, and then call `ata_host_resume()`.

## Dependencies
- Depends on PCI resource management helpers (`pcim_*`), libata BMDMA interfaces, and DMA mask setup.
- The source is compile-time sensitive to `CONFIG_PATA_HPT3X3_DMA`, which materially changes capabilities and port operations.

## Integration Points
- Hooks into libata through `ata_host_alloc_pinfo()`, `ata_host_activate()`, `ATA_BMDMA_SHT(DRV_NAME)`, and `ata_bmdma_interrupt`.
- Uses controller-specific BAR4 layout instead of standard legacy-taskfile BARs, so address construction is part of driver integration.

## Risks
- The controller is errata-prone around DMA; the file explicitly guards against hangs if DMA is not stopped before freezing.
- DMA support is conditional and marked as needing more debug, so feature differences between builds matter.
- Timing programming is compact but opaque; mistakes in bit packing affect both PIO and DMA operation immediately.

## Test/Build Signals
- A successful build should exercise both the DMA-enabled and non-DMA code paths depending on configuration.
- Runtime health signals are successful BAR4 mapping, host activation, and stable suspend/resume with `hpt3x3_init_chipset()` rerun.
- There are no selftests; ATAPI DMA intentionally returns unsupported when DMA hooks are enabled.
