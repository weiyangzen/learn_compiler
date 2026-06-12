# Research: sources/linux/drivers/ata/pata_cmd640.c

## Purpose
`pata_cmd640.c` supports the notoriously quirky CMD640 PCI PATA controller. The driver keeps the controller in conservative PIO mode, stores per-device timing bytes for the shared secondary channel, and explicitly disables risky FIFO/prefetch behavior during hardware initialization.

## Important APIs and data structures
- `struct cmd640_reg` stores the last selected secondary-device index and cached timing bytes for devices 2 and 3.
- `cmd640_set_piomode()` computes ATA timings, merges setup constraints for the shared second channel, and either writes registers immediately or caches `DRWTIM23` bytes for deferred loading.
- `cmd640_qc_issue()` reloads the shared secondary timing register when commands switch between master and slave on channel 1.
- `cmd640_port_start()` allocates `struct cmd640_reg` as port-private state.
- `cmd640_sff_irq_check()` polls interrupt status from different config bytes depending on the port.
- `cmd640_hardware_init()` programs safe defaults, disables problematic FIFO behavior, and sets burst size.

## Control flow
1. `cmd640_init_one()` enables the PCI device, applies `cmd640_hardware_init()`, and registers one `ata_port_info` through `ata_pci_sff_init_one()`.
2. Port start allocates per-port timing cache so secondary-channel mode switching can happen cheaply in the hot path.
3. PIO mode setup writes primary-channel timing directly, but for the secondary channel it stores per-device timing and only keeps shared setup timing live.
4. `cmd640_qc_issue()` checks whether a secondary-channel command changes devices and, if so, rewrites `DRWTIM23` before falling through to standard SFF command issue.
5. Resume replays hardware init before `ata_host_resume()`.

## Dependencies
This driver depends on PCI config-space programming, libata SFF core, ATA timing helpers, and devm allocation for small per-port state. There is no DMA support.

## Integration points
The integration is intentionally minimal: one PIO-only `ata_port_info`, generic ATA PCI PM hooks, and custom SFF IRQ/timing hooks to cope with the shared timing model. It fits into libata by emulating a standard two-port controller despite the odd register semantics.

## Risks
The controller has a poor hardware reputation and the source reflects that by forcing slow, conservative settings. Secondary-channel timing is swapped lazily during command issue, so an error there could cause device-to-device corruption. Because the driver only targets the PCI variant, unsupported VLB behavior is explicitly left out.

## Test/build signals
Signals include explicit resume reinitialization and comments documenting why aggressive hardware features are disabled. There are no tests in the file. Validation should focus on secondary-channel master/slave switching, interrupt detection, and suspend/resume persistence of the conservative init state.
