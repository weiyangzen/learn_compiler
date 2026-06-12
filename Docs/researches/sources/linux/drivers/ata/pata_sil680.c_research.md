# Research: sources/linux/drivers/ata/pata_sil680.c

## Purpose
This file implements libata support for the Silicon Image SIL680 PATA controller. It handles cable detection, PIO/DMA timing programming, clock/mode initialization, optional MMIO-based command execution, and resume-time chip reinitialization.

## Important APIs/data structures
- `sil680_selreg()` / `sil680_seldev()`: compute PCI config offsets for per-port and per-device control registers.
- `sil680_cable_detect()`: reads a PCI config bit to distinguish 40-wire vs 80-wire cable.
- `sil680_set_piomode()`: programs per-device and shared taskfile timing registers and adjusts IORDY bits.
- `sil680_set_dmamode()`: configures MWDMA or UDMA timing and enable bits based on chip clocking.
- `sil680_sff_exec_command()`: issues commands through MMIO then performs a posted-read flush using BMDMA MMIO space.
- `sil680_sff_irq_check()`: checks interrupt-pending state via PCI config space.
- `sil680_init_chip()`: central hardware init routine that normalizes cache/clock registers, sets baseline timings, decides whether MMIO is usable, and reports clock mode.
- `sil680_init_one()`: chooses between UDMA6 and slower UDMA5 profiles, optionally allocates an MMIO host, otherwise falls back to generic PCI I/O-port registration.

## Control flow
Probe enables the PCI device, calls `sil680_init_chip()`, and downgrades to the slower capability profile if the clock comes up in the 100 MHz configuration. If MMIO is recommended and BAR5 can be mapped, the driver allocates an ATA host directly, populates per-port command/control/BMDMA MMIO addresses, and activates the host with `ata_host_activate()`. Otherwise it falls back to `ata_pci_bmdma_init_one()`. During runtime, libata calls the timing functions to update PCI config registers, `sil680_sff_exec_command()` for command issue when using the custom ops, and `sil680_sff_irq_check()` for interrupt polling. Resume calls `sil680_init_chip()` again and then resumes the host.

## Dependencies
- PCI config register programming and BAR mapping.
- libata BMDMA32 infrastructure and standard SFF port helpers.
- DMA mask configuration via `dma_set_mask_and_coherent()`.
- Architecture-specific MMIO decision path guarded by `CONFIG_PPC` and `machine_is(cell)`.

## Integration points
- Registered as PCI driver `pata_sil680` for `PCI_DEVICE_ID_SII_680`.
- Uses `ata_bmdma32_port_ops` inheritance to supply 32-bit data-path behavior.
- Can register via either `ata_host_activate()` with MMIO setup or `ata_pci_bmdma_init_one()` with legacy resources.
- Resume hook `sil680_reinit_one()` reapplies chip programming after PM restore.

## Risks
- Initialization contains clock forcing and undocumented config writes; misprogramming could leave the controller disabled.
- MMIO is only attempted in narrow conditions, so behavior differs materially across platforms.
- Shared taskfile timing between paired devices means PIO configuration must consider the slowest peer.
- The driver explicitly logs an error when clocking appears disabled and aborts probe in that case.

## Test/build signals
- Advertises `ATA_UDMA6` when 133 MHz timing is available and `ATA_UDMA5` otherwise.
- Uses standard libata PCI activation paths and generic PM resume helper wrapper.
- Presence of both MMIO and I/O-port registration paths is a notable build/runtime integration signal.
