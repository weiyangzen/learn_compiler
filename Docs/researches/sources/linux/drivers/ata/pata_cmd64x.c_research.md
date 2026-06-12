# Research: sources/linux/drivers/ata/pata_cmd64x.c

## Purpose
`pata_cmd64x.c` covers several CMD64x-family PCI controllers with differing UDMA reliability, interrupt signaling, cable detection, and revision quirks. It exposes a mostly standard BMDMA libata interface but swaps port operation tables and capability masks depending on device and revision.

## Important APIs and data structures
- `cmd64x_set_timing()` computes PIO/MWDMA timing, merges shared setup timing on the secondary channel, and writes controller-specific timing registers.
- `cmd64x_set_dmamode()` sets per-device DMA enable bits and UDMA timing/control fields, or falls back to `cmd64x_set_timing()` for MWDMA.
- `cmd64x_sff_irq_check()` / `cmd64x_sff_irq_clear()` and `cmd648_*` variants handle two different interrupt-reporting schemes.
- `cmd646r1_bmdma_stop()` is a placeholder quirk hook for an early revision.
- `cmd64x_fixup()` normalizes PCI latency and memory-read-line behavior.
- `cmd64x_init_one()` selects between several `ata_port_info` entries, including revision-based overrides for CMD646.

## Control flow
1. Probe enables the device, upgrades or downgrades the selected port info based on exact CMD646 revision, and applies `cmd64x_fixup()`.
2. The driver then checks port-enable bits in `CNTRL`, with special handling for Mobility bridges whose enable reporting is unreliable.
3. Libata registration uses `ata_pci_bmdma_init_one()` with per-port dummy substitution when a channel is disabled.
4. Runtime mode programming goes through `cmd64x_set_piomode()` and `cmd64x_set_dmamode()`, while IRQ handling uses whichever scheme matches the chosen ops table.
5. Resume repeats the fixup sequence and resumes the libata host.

## Dependencies
The source depends on PCI config-space access, standard libata BMDMA support, ATA timing computation, and some platform-specific conditionals such as the PPC UDMA fixup.

## Integration points
Integration is centered on the `cmd_info[]` capability table and revision-conditioned `ppi` overrides. The file also integrates with generic PM and with bridge topology by detecting Mobility secondary bridges and ignoring misleading port-disable bits.

## Risks
This driver carries hardware-specific branching for 643, multiple 646 revisions, 648, and 649, so regression risk is concentrated in revision detection and interrupt-style selection. Early revisions are explicitly broken for UDMA, and the placeholder `cmd646r1_bmdma_stop()` comment suggests unresolved legacy behavior.

## Test/build signals
Build signals include multiple port-ops tables, PM resume coverage, and explicit notices when BIOS/bridge state disables ports. Testing should cover per-revision capability mapping, cable detection on 648/649, and both interrupt-clear paths.
