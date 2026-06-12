# Research: sources/linux/drivers/ata/pata_cs5520.c

## Purpose
`pata_cs5520.c` supports the unusual Cyrix CS5510/CS5520 IDE engine, whose DMA operation is driven through PIO-tuned timings rather than standard ATA DMA timing semantics. The driver therefore treats PIO timing programming as the core setup step and wires the host manually instead of relying completely on generic PCI IDE helpers.

## Important APIs and data structures
- `struct pio_clocks` and `cs5520_pio_clocks[]` define controller-specific address/assert/recovery timing values.
- `cs5520_set_timings()` writes command, read, and write timing bytes for one device.
- `cs5520_port_ops` inherits `ata_bmdma_port_ops` but overrides `qc_prep` with `ata_bmdma_dumb_qc_prep`, indicating a simple PRD engine.
- `cs5520_init_one()` manually checks enable bits, enables DMA mode if firmware left it off, allocates the host, maps legacy command/control I/O plus BAR2 BMDMA space, requests legacy IRQ 14/15, and registers the host.
- `cs5520_pci_device_suspend()` is custom because the non-pure-ATA device must not be disabled on suspend.

## Control flow
1. Probe enables the PCI device and reads config byte `0x60` to determine which channels are present.
2. It conditionally substitutes dummy ports, forces DMA enable if BIOS disabled it, sets the MWDMA mask from the PCI ID's `driver_data`, and allocates the host.
3. The driver manually maps fixed legacy ATA I/O addresses plus BAR2 for BMDMA, fills both `ata_ioports`, starts the host, then requests IRQ 14/15 for non-dummy ports.
4. Runtime mode changes only program PIO timings via `cs5520_set_piomode()`.
5. Suspend/resume preserve the odd device behavior by saving state without disabling the PCI function and restoring DMA enable afterward.

## Dependencies
The file depends on libata BMDMA core, PCI managed mapping helpers, fixed x86-style legacy port addresses, and DMA mask configuration. It does not implement custom DMA callbacks; the hardware's unusual behavior is captured mainly in capability and timing programming.

## Integration points
Integration is more manual than most PCI IDE drivers because the source builds and registers the host directly, requests legacy IRQs itself, and uses dummy ports when BIOS disables a channel. PM integration is custom for suspend and generic for resume helpers.

## Risks
The hardware model is unusual enough that the header comment labels the driver experimental. Legacy I/O and IRQ assumptions make the integration platform-sensitive. Because DMA behavior depends on PIO timing correctness, any future attempt to “simplify” the driver toward normal DMA semantics would be risky.

## Test/build signals
Signals include explicit warnings when DMA mode was disabled by firmware and specialized suspend handling. There are no self-tests. Important validation points are channel-enable detection, legacy IRQ registration, DMA-capable transfers on PIO-only devices, and suspend/resume without disabling the multifunction device.
