# Research: sources/linux/drivers/ata/pata_cs5535.c

## Purpose
`pata_cs5535.c` supports the Geode/CS5535 IDE block, whose timing controls live in MSRs instead of ordinary PCI config-space registers. The driver is relatively compact because the hardware exposes one primary port and straightforward timing tables for PIO, MWDMA, and UDMA.

## Important APIs and data structures
- The `ATAC_*` MSR constants name per-device PIO and DMA timing registers plus controller-global state.
- `cs5535_cable_detect()` reads cable information from PCI config byte `0x48`.
- `cs5535_set_piomode()` writes paired command/data timing values via `wrmsr()` and preserves the controller's “PIO format 1” bit in the DMA MSR.
- `cs5535_set_dmamode()` selects one timing word from either `udma_timings[]` or `mwdma_timings[]` and writes it into the per-device DMA MSR.
- `cs5535_init_one()` uses one `ata_port_info` and pairs the active port with `ata_dummy_port_info` because the hardware exposes only one usable channel.

## Control flow
1. Probe matches the CS5535 PCI function and immediately registers it through `ata_pci_bmdma_init_one()`.
2. Cable detection runs from PCI config space, but actual timing changes are performed through MSRs.
3. PIO setup may also rewrite the peer device timing if the selected command timing needs to match the slower device.
4. DMA setup updates only the target device's MSR timing field after preserving format state.
5. Suspend/resume are handled by generic ATA PCI PM helpers.

## Dependencies
The file depends on x86 MSR access, libata BMDMA support, and standard PCI probe/PM wiring. No custom interrupt or DMA-engine logic is present.

## Integration points
The driver integrates with libata through a normal BMDMA port-ops table, but its real hardware integration is through `rdmsr()`/`wrmsr()` rather than PCI timing bytes. It also intentionally exposes only one active port.

## Risks
MSR programming is architecture-specific and less transparent than PCI config-space writes, so portability and debug visibility are limited. Command timing must be coordinated across both devices, and an error there affects the whole channel. The file comments also mention pending errata review for serialization concerns.

## Test/build signals
Build signals include a simple PCI driver and generic PM hooks. There are no self-tests or debug traces beyond libata logging. Useful validation should focus on MSR-timing updates, cable detect correctness, and mixed-device PIO command timing behavior.
