# Research: sources/linux/drivers/ata/pata_atp867x.c

## Purpose
`pata_atp867x.c` supports Acard/Artop ATP867A/B multi-port PCI PATA controllers. It manually maps a large shared I/O BAR, allocates per-port private timing-register pointers, and programs both PIO and UDMA timing based on controller-local registers rather than standard PCI IDE timing layout.

## Important APIs and data structures
- `struct atp867x_priv` stores per-port MMIO pointers for DMA mode, master/slave PIO speed, 8-bit PIO speed, and a detected 66MHz-bus flag.
- `atp867x_set_piomode()` merges peer 8-bit timing, clears DMA mode bits for the target device, and writes active/recovery clocks through helper converters.
- `atp867x_set_dmamode()` translates libata UDMA modes into controller-specific bit patterns and compensates for 66MHz-bus safety rules.
- `atp867x_set_priv()` binds MMIO register addresses into each `ata_port`'s private data.
- `atp867x_fixup()` initializes global port-speed and preread registers, forces burst-related control bits, and slows UDMA5 on rev-B parts.
- `atp867x_ata_pci_sff_init_host()` maps BAR0, fills each port's ATA/BMDMA addresses, allocates per-port private data, and sets DMA masks.

## Control flow
1. `atp867x_init_one()` enables the PCI function, allocates a four-port host, and calls `atp867x_ata_pci_sff_init_host()`.
2. Host setup maps BAR0, derives per-port command/control/BMDMA windows, allocates `struct atp867x_priv` for each port, and applies controller-wide fixups.
3. Runtime PIO and DMA mode changes go through the per-port private register block and controller-local 66MHz safety policy.
4. Once ports are configured, `ata_host_activate()` installs generic `ata_bmdma_interrupt()` handling for the whole device.
5. Resume simply replays `atp867x_fixup()` and resumes the libata host.

## Dependencies
The driver depends on libata BMDMA port ops, PCI managed I/O mapping, coherent DMA mask setup, and standard ATA timing calculation helpers. It uses controller-specific MMIO offsets heavily and does not rely on conventional PCI IDE timing registers.

## Integration points
The key integration point is the four-port `ata_host_alloc_pinfo()` allocation, which differs from the usual two-port PCI IDE assumption. It also uses generic ATA PCI PM and the standard BMDMA interrupt path once its custom register layout has been described to libata.

## Risks
This hardware has a large amount of custom register programming, and mode selection depends on bus-frequency assumptions and device revision checks. A wrong BAR map or per-port offset would corrupt multiple channels. The driver also reports cable type as unknown unless a subsystem override fires, so upper layers may have to negotiate conservatively.

## Test/build signals
Signals include verbose port-address debug helpers, explicit DMA mask setup, and PM restore logic. There are no self-tests. High-value validation areas are four-port enumeration, 66MHz timing adjustments, rev-B UDMA5 throttling, and mixed master/slave timing reconfiguration.
